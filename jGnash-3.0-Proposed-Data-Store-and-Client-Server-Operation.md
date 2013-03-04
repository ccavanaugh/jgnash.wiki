* Use the existing 2.x Data Store (XStream)

* Client Server Operation is completely independent of the Data Store.  Example, would no longer utilize db4o for client server operations, and would not depending on something like Hibernate.

* Create a jGnash specific API to request (Pull) information and submit data change requests.  Maintain the existing MessageBus so client does not have to poll for changes.
    * WebSocket ? (Modern Browser)
    * RPC ?
    * Simple protocol (Mina)?