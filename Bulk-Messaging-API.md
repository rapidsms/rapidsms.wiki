## Background

The current routing process requires that each outgoing message be processed individually.  This means, for every message:

* All outgoing() methods for all Apps have to be called.  This can involve hitting a database (as an example, outgoing might check a blacklist or whitelist to see if a message is allowed to be sent) or evaluating the same trivial yes/no condition for every message, even when redundant (for instance, checking to see if it's a polite time to send an SMS and blocking all messages if it's 2 in the morning).
* Potentially, a single insert for each message (if contrib.messagelog is enabled).
* A GET request or corresponding send action to the backend.

Many backends support the ability to send the same message in bulk to a list of recipients, and the idea is to leverage this functionality.

## Design Proposals

* Add ``send_bulk``, alongside ``send``, to the ``rapidsms.router.api`` messaging API
* Add ``send`` to ``rapidsms.backends.BackendBase`` to raise a ``NotImplementedError`` by default. Child classes must override this function.
* Add ``send_bulk`` to ``rapidsms.backends.BackendBase`` that calls ``send`` with each iterable. Child classes can override this function if they support a bulk messaging API.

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

### @HandlesBulk(True|False) decorator

One solution would be to decorate the send() and outgoing() methods of BaseRouter and AppBase, respectively.  If the argument is False, the decorator unpacks the list and calls the decorated function for each member of the list.  If True, the decorator could potentially wrap individual identities in an list, or just chain directly to the function with the arguments unchanged.