The connection system is based on three tables.

## Connection
A connection is a "link" between two entities (uranime and an external source). The entities can be shows, episodes etc.
Durarara! (uranime) <---- Connection ----> Durarara! (anidb)

## Connection-Attribute-Types
A table that defines what kind of connection-attributes are available.
Types of connections:
* Seasons: Fetch season from site. Requires you to have a seasons array as well. 
* Manual mapping: Don't do any automatic mapping. (Locks the show for the scrapers but not the admins/moderators)
* Clone: Clone the anime episodes into uranime.

## Scenarios (x/x = main-entries/episodes)
* Anime: Break Blade (Movies). 

c = collection, e[1-9] entry 1-9

| Anime                      | TheTvDb | AniDb  | MyAnimeList | TheMovieDb | Trakt | Uranime |
| -------------------------- |:-------:|:------:|:-----------:|:----------:|:-----:|:-------:|
| Break Blade (Movies)   | [c](http://thetvdb.com/?tab=series&id=179791&lid=7)   |  [c](http://anidb.net/perl-bin/animedb.pl?show=anime&aid=7103)  | [e1](http://myanimelist.net/anime/6772/Break_Blade_1:_Kakusei_no_Toki) [e2](http://myanimelist.net/anime/8514/Break_Blade_2:_Ketsubetsu_no_Michi) [e3](http://myanimelist.net/anime/9252/Break_Blade_3:_Kyoujin_no_Ato) [e4](http://myanimelist.net/anime/9465/Break_Blade_4:_Sanka_no_Chi) [e5](http://myanimelist.net/anime/9724/Break_Blade_5:_Shisen_no_Hate) [e6](http://myanimelist.net/anime/10092/Break_Blade_6:_Doukoku_no_Toride) | [c](http://www.themoviedb.org/collection/102940-break-blade-collection) [e1](http://www.themoviedb.org/movie/55426-break-blade-1-kakusei-no-toki) [e2](http://www.themoviedb.org/movie/55430-break-blade-2-ketsubetsu-no-michi) [e3](http://www.themoviedb.org/movie/55431-break-blade-3-kyoujin-no-ato) [e4](http://www.themoviedb.org/movie/55435-break-blade-4-sanka-no-chi) [e5](http://www.themoviedb.org/movie/55437-break-blade-5-shisen-no-hate) [e6](http://www.themoviedb.org/movie/55438-break-blade-6-doukoku-no-toride) |   [c](http://trakt.tv/show/broken-blade) |         |
|                            |         |        |             |            |       |         |
|                            |         |        |             |            |       |         |

```md
In anidb it's one entry with multiple episodes/movie parts, while in themoviedb it's represented as
```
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