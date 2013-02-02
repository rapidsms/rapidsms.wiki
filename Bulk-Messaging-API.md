Please see the Bulk Messaging API [pull request](https://github.com/rapidsms/rapidsms/pull/239) for implementation details.

## Background

The current routing process requires that each outgoing message be processed individually.  This means, for every message:

* All outgoing() methods for all Apps have to be called.  This can involve hitting a database (as an example, outgoing might check a blacklist or whitelist to see if a message is allowed to be sent) or evaluating the same trivial yes/no condition for every message, even when redundant (for instance, checking to see if it's a polite time to send an SMS and blocking all messages if it's 2 in the morning).
* Potentially, a single insert for each message (if contrib.messagelog is enabled).
* A GET request or corresponding send action to the backend.

Many backends support the ability to send the same message in bulk to a list of recipients, and the idea is to leverage this functionality.

## Use Cases

* Broadcast to a group of 1 million users from a Django view.

## Design Proposals

* Modify ``MessageBase`` to accept multiple connections.
* Update ``send`` to pass multiple connections (within a message object) to the Router. [Send](http://rapidsms.readthedocs.org/en/latest/topics/router/messaging.html#sending-messages) already supports multiple connections, so the API will not change.
* Add ``send`` to ``rapidsms.backends.BackendBase`` to raise a ``NotImplementedError`` by default. Child classes must override this function.
* Update ``Backend.send`` to always expect multiple connections. Change signature to accept ``text`` and ``identities``, rather than a message object. This will make it easier to queue many message to be sent with the ``CeleryRouter``.
* Update ``BaseRouter`` to inspect outbound message connections, group by backend, and call ``backend.send`` for each one.
* Update ``CeleryRouter`` to outbound sending tasks by backend.

### API example

```python
from rapidsms.router import send
from rapidsms.models import Connection

# single connection (already in v0.10.0)
send("hello!", connection)
# multiple connections (already in v0.10.0, but calls send_outgoing() for each connection)
send("hello!", [connection1, connection2])
# QuerySet connections (new feature)
send("hello!", Connection.objects.filter(...))
```

### Message changes

Message objects can now contain many ``connections``, rather than just a single ``connection``.

```python
class MessageBase(object):
    """Basic message representation with text and connection(s)."""

    def __init__(self, connections, text, fields=None):
        self.connections = connections
        self.text = text
```

### Router changes

Since ``BaseMessage.connections`` may include multiple backends, we need to group identities and send, respectively.

```python
class BaseRouter(object):

    def send_outgoing(self, msg):
        """Process message through outgoing phases and pass to backend(s)."""
        self.info("Outgoing: %s" % msg)
        continue_sending = self.process_outgoing_phases(msg)
        if continue_sending:
            self.send_to_backend(msg)

    def send_to_backend(self, msg):
        """Pass processed message to backend(s)."""
        grouped_identities = self.group_outgoing_identities(msg)
        for backend_name, identities in grouped_identities.iteritems():
            backend = self.backends[backend_name]
            backend.send(text=msg.text, identities=identities)
```

### Backend support

Assume multiple identities by default. Here's an example using Kannel's support for multiple recipients ([send-sms](http://kannel.org/download/kannel-userguide-snapshot/userguide.html#AEN4981)).

```python
class KannelBackend(BackendBase):

    def prepare_message(self, text, identities):
        """Prepare URL query string with message context."""
        query = {}
        query['to'] = ' '.join(identities)
        query['text'] = text
        return query

    def send(self, text, identities):
        """Open request to Kannel instance."""
        self.info('Sending message: %s' % text)
        url_args = self.prepare_message(text, identities)
```

## Implications

* **Translation support** at the message level is no longer a simple relationship. ``BaseMessage.connections`` can contain any number of Contact-specific languages. I suggest we remove all translation-specific functionality from the Message classes.
* **OutgoingMessage.sent** should be removed, since ``BaseMessage.connections`` may use different backends.

## DatabaseRouter

A ``DatabaseRouter`` is useful for the following reasons:

* All messages are stored in the database, providing easy access to store, update, and track message status.
* Sending status can be monitored, which is useful when sending bulk messages.

## Ongoing Questions

### AppBase design
* Will AppBase similarly have ``outgoing_bulk`` and ``outgoing`` methods?

### Message design
* Will outgoing message objects (and models) now have multiple recipients, or will an overarching object/model tie them together in the case of a bulk message?