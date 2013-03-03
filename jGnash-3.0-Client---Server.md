# Database / Object Structure
The jGnash 2.x architecture is a hierarchy based object structure.  [XStream](http://xstream.codehaus.org/) is used to persist the object structure in an XML and binary format.  This has proven to be very robost, and if needed, the XML file can be hand edited to address errors.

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



* Mixture of the Observer pattern with a pull API
