## Background

The current routing process requires that each outgoing message be processed individually.  This means, for every message:

* All outgoing() methods for all Apps have to be called.  This can involve hitting a database (as an example, outgoing might check a blacklist or whitelist to see if a message is allowed to be sent) or evaluating the same trivial yes/no condition for every message, even when redundant (for instance, checking to see if it's a polite time to send an SMS and blocking all messages if it's 2 in the morning).
* Potentially, a single insert for each message (if contrib.messagelog is enabled).
* A GET request or corresponding send action to the backend.

Many backends support the ability to send the same message in bulk to a list of recipients, and the idea is to leverage this functionality.

## Use Cases

* Broadcast to a group of 1 million users from a Django view.

## Design Proposals

* Add ``send_bulk``, alongside ``send``, to the ``rapidsms.router.api`` messaging API
* Add ``send`` to ``rapidsms.backends.BackendBase`` to raise a ``NotImplementedError`` by default. Child classes must override this function.
* Add ``send_bulk`` to ``rapidsms.backends.BackendBase`` that calls ``send`` with each iterable. Child classes can override this function if they support a bulk messaging API.
* Allow ``send`` and ``send_bulk`` to be called with a list of connections as well as identities.

### send_bulk

``send`` currently functions like so:

```python
from rapidsms.router import send
send("hello", identity="12223334444", backend_name="example-backend")
```

How should ``send_bulk`` function?

```python
from rapidsms.router import send_bulk
send_bulk("hello", identities=["12223334444", "98887776666"], backend_name="example-backend")
```

## Ongoing Questions

### AppBase design
* Will AppBase similarly have ``outgoing_bulk`` and ``outgoing`` methods?

### Message design
* Will outgoing message objects (and models) now have multiple recipients, or will an overarching object/model tie them together in the case of a bulk message?

### Backend example
* Considering an example of a real backend implementation might be useful. Can someone stub out ``send_bulk`` for the Kannel backend here?

[Kannel `send-sms` API](http://kannel.org/download/kannel-userguide-snapshot/userguide.html#AEN4974)

Example implementation:

```python
  from urllib import quote_plus
  from urllib2 import urlopen

  # assume kannel_url is pre-loaded with static params such as username, password, smsc, etc.
  # see API documentation at kannel.org
  kannel_url = 'http://localhost:1234/send-sms?username=user&password=pass&from=1234&smsc=mtn'

  def send_bulk(identities_list, text):
      self.kannel_url += "&to=" + "+".join(identities_list) + "&text=" + quote_plus(text)
      response = urlopen(url, timeout=15)
```
