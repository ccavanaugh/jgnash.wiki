Use the existing 2.x Data Store (XStream).  It is known to be very stable, no need to reinvent the wheel.

The jGnash data structure is simply a graph of POJO inside a HashMap.  Any object that needs to be discoverable is given a UUID at time of creation.  References between objects are maintained and easily handled by XStream for serialization and deserialization.  This however makes client server operations difficult because maintaining object references between multiple clients and the servers can be tricky.  Use of db4o made this transparent with minimal code.

# Proposal #

Make Client Server Operation is completely independent of the Data Store.  It would no longer utilize db4o for client server operations, and would not dependent on something like Hibernate. The benefit is storage neutral code should more efficient means be investigated.

Instead of using a graph of objects and maintaining references to the objects, utilize a fast map using UUID's for lookup (Similar to jGnash 1.x). When object are updated, the object is simply replaced in the fast map.  Because objects are looked up, there is little risk of leaking objects upon UI updates and the clients only need to keep the map in sync with the server.



The desktop application could be maintained as is with a new dao and leave existing db4o in place until new code base is complete.

## Desktop Client ##
Create a remote dao type to handle the remote connection leaving the UI code untouched.  Benefit is standard code and no performance impact to users who work with local files.

Remote dao could utilize a SQL or Graph database with remote capabilities.  It would maintain the xml or bxds file format for simplicity, but create a temporary native database (SQL, Graph) at runtime.  At shutdown and period periods when idle, the database to saved back to the xml or bxds format.
>The benefit is there is not a need to be careful with schema changes, the user only has one data file to
>worry about protecting and backing up.  Moving between local use and client / server use would be transparent.

> Leveraging existing client / server technologies with a simple dao and conversion wrapper make additional of new remote backends relatively simple instead of growing custom code.  The negative aspect is additional dependencies and the bloat of unused capabilities.

## Remote / Web / Handheld Client ##
Create a jGnash specific API to request (Pull) information and submit data change requests.  Maintain the existing MessageBus so client does not have to poll for changes.  The API could be a wrapper around the existing Engine API.
* Use WebSocket (Modern Browser, not Java Specific, Established Standard), bidirectional.
* RPC over WebSocket

The API could support some basic calculations and reporting capability making it easy to create a light weight hand help app.

A web server could be embedded to create a self contained application.
* GWT interface
    