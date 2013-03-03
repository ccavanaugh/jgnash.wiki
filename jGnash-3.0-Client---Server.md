# High Level Overview
## jGnash 2.x Database / Object Structure
The jGnash 2.x architecture is a hierarchy based object structure.  [XStream](http://xstream.codehaus.org/) is used to persist the object structure in an XML and binary format.  XStream manages the object hierarchy automatically upon serialization and deserialization.  The same API as the Java serialization mechanism is used to handle transient object members as needed.  In theory, ObjectOuputStream and ObjectInputStream could be used to serialize the file.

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

Engine instances are named and mapped allowing multiple Engines / Databases to be used within the same UI should the necessary support be added.  The plan was to create an archive mechanism allowing old transactions to be loaded on demand from an "Archive" database keeping the database of the active year much smaller to improve speed. 

