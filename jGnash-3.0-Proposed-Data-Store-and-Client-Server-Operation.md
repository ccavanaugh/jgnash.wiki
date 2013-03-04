Use the existing 2.x Data Store (XStream).  It is known to be very stable, no need to reinvent the wheel.

Make Client Server Operation is completely independent of the Data Store.  It would no longer utilize db4o for client server operations, and would not dependent on something like Hibernate. The benefit is storage neutral code should more efficient means be investigated.

Create a jGnash specific API to request (Pull) information and submit data change requests.  Maintain the existing MessageBus so client does not have to poll for changes.  The API could be a wrapper around the existing Engine API.
    * Use WebSocket ? (Modern Browser, not Java Specific, Established Standard), bidirectional.
    * RPC ?

The API could support some basic calculations and reporting capability making it easy to create a light weight hand help app.

The desktop application could be migrated to use the wrapper API to maintain support for multiple users.

A web server could be embedded to create a self contained server application.
    * GWT
    