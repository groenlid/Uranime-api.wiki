The connection system is based on three tables.

## Connection
A connection is a "link" between two entities in uranime. The entities can be shows, episodes etc.
Durarara! (uranime) <----Connection----> Durarara! (anidb)

## Connection-Attribute-Types
A table that defines what kind of connection-attributes are available.
Types of connections:
* Seasons: Fetch season from site. Requires you to have a seasons array as well. 
* Manual mapping: Don't do any automatic mapping. (Locks the show for the scrapers but not the admins/moderators)
* Clone: Clone the anime episodes into uranime.
* Special: 

## Examples

### Break blade
```json
{
  "title": "Break Blade",
  "lock": {
    "level": "administrator",
    "locked": true,
    "reason": "The reason behind the locking.. Can lock on anime or episode/movies."
  },
  "connections": {
    "anidb": [
      {
        "id": 10444,
        "link": "http://anidb.net/perl-bin/animedb.pl?show=anime&aid=10444",
        "mapping": "clone"
      }
    ],
    "thetvdb": [
      {
        "id": 179791,
        "mapping": "seasons",
        "seasons": [
          0
        ]
      }
    ],
    "themoviedb": [
      {
        "id": 55426,
        "mapping": "manual"
      },
      {
        "id": 55430,
        "mapping": "manual"
      },
      {
        "id": 55431,
        "mapping": "manual"
      }
    ],
    "myanimelist": [
      {
        "id":6772
      }
    ]
  }
}
```