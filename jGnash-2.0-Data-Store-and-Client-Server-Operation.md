## jGnash 2.x Data Store / Object Structure
The jGnash 2.x architecture is a hierarchy based object structure.  [XStream](http://xstream.codehaus.org/) is used to persist the object structure in an XML and binary format.  XStream manages the object hierarchy automatically upon serialization and deserialization.  The same API as the Java serialization mechanism is used to handle transient object members as needed.  In theory, ObjectOuputStream and ObjectInputStream could be used to serialize the data.

* Config
* CurrencyNode
* SecurityNode
    * SecurityHistoryNode
* Account
    * Child Account
        * Transaction
            * Transaction Entry
    * Transaction
        * Transaction Entry
* Budget

This has proven to be very robust, and if needed, the XML file can be hand edited to address errors.

## Engine API

An Engine instance is used to make any type of change to the accounting data, whether it be changes to Accounts, Transactions, Budgets, etc.  The Engine API validates data preventing corruption.  A Transaction Factory exists to simply generation of Transactions and promote code reuse between the transaction register and import utilities.

Transactions are treated as immutable objects, i.e. if they are changed, they are never edited in place.  They must be deleted and a replacement transaction added.

Accounts, Currencies, and securities are mutable.

Engine instances are named and mapped allowing multiple Engines / Databases to be used within the same UI should the necessary support be added.  
_The plan was to create an archive mechanism allowing old transactions to be loaded on demand from an "Archive" database keeping the database of the active year much smaller to improve speed._

When changes are successfully made to the database, messages are emitted to registered listeners via the MessageBus.  Messages are not sent until the change to the database is complete.  Registered listeners are kept as WeakReferences preventing memory leaks and simplifying how UI components are destroyed

## User Interface
The UI utilizes the Observer pattern to listen to Engine events.  UI components are highly decoupled from each other and are responsible to handling Engine event on a per component basis.  As an example, you can have the same account's transaction register open in the main UI as well as a stand alone window.  Each window is independent and will process changes to the account independently... they do not know each other exist.

When the UI pushes a change to the Engine, it does not assume that the change was successful. It will not register a change until an event is received from the engine indicating a change has occurred.

# 2.x Client / Server Operation
The current client / server is implemented using the [db4o](http://www.db4o.com/) database.  As newer releases of db4o have been pushed out, it's been difficult update to later releases without suffering corruption issues because of the new Transparent Activation architecture.  Also, development of db4o seems to have slowed significantly since being purchased by Versant.

When operating in a client / server operation, the Engine events are pushed to the client by serializing the message events using XStream and using the [Mina](http://mina.apache.org/) library to handle the network protocol.  The messages are eventually decoded into a pushed to the UI.

As designed, the same UI code is used for local operation or Client / Server operation.  The db4o databases handles the syncing of remote database with the client side and the UI responds to the decoded networked messages.