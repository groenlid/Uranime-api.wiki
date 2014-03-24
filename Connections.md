The connection system is based on three tables.

## Connection
A connection is a "link" between two entities in uranime. The entities can be shows, episodes etc.

Durarara! (uranime) <----Connection----> Durarara! (anidb)

## Connection-Attributes
A connection attribute is something that defines the connection and tells the system what to get or send to/from the associated site.

## Connection-Attribute-Types
A table that defines what kind of connection-attributes are available.
Types of connections:
* Season: Fetch season from site. 
* Manuel mapping: Don't do any automatic mapping. (Locks the show)
