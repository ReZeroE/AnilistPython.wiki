# Anime Overview
The following functions are supported by AnilistPython version 0.1.1.
* [☆](https://github.com/ReZeroE/AnilistPython/wiki/Anime#retrieve-by-name-online) `.get_anime()` - search anime by name (online)
* [☆](https://github.com/ReZeroE/AnilistPython/wiki/Anime#retrieve-by-name-offline---beta) `.get_anime_from_database()` - search anime by name (offline - BETA)
* [☆](https://github.com/ReZeroE/AnilistPython/wiki/Anime#retrieve-by-genre-year-score) `.search_anime()` - search anime by genre, year, and/or score
* [☆](https://github.com/ReZeroE/AnilistPython/wiki/Anime#retrieve-by-id) `.get_anime_with_id()` - search anime by ID
* [☆](https://github.com/ReZeroE/AnilistPython/wiki/Anime#get-anime-id) `.get_anime_id()` - get anime ID
* [☆](https://github.com/ReZeroE/AnilistPython/wiki/Anime#print-anime-info) `.print_anime_info()` - print anime information

***

# Retrieve by name (online)
- Function: `.get_anime()`

AnilistPython offers the ability to retrieve the anime information when given the name of the anime. The name of the anime does not have to be exactly accurate (the search engine will automatically resolve this). 

```python
from AnilistPython import Anilist
anilist = Anilist()

anime_dict = anilist.get_anime('Seraph of the End')
```


☆ **Manually Select Result:** The function `.get_anime()` allows to user to select which of the top three search results should be retrieved. (`manual_select` is set to `False` by default)

```python
anime_dict = anilist.get_anime('Seraph of the End', manual_select=True)
```


☆ **Deepsearch Feature:** The function `.get_anime()` is currently supported by DeepSearch. DeepSearch is a built-in extension that helps AnilistPython to return more accurate search results. Although the DeepSearch module is favorable to use in most cases, it does, however, take around 15% more time to retrieve the information.
```python
anime_dict = anilist.get_anime('Seraph of the End', deepsearch=True)
```

***

# Retrieve by name (offline) - BETA
- Function: `.get_anime_from_database()`

The use of this function is _**not advisable**_ at its current state. This allows the user to retrieve anime with a given name offline from the local databases. 
```python
from AnilistPython import Anilist
anilist = Anilist()

anime_list = anilist.get_anime_from_database('Seraph of the End')
```
The `anime_list` will contain all the close search results for the anime named "seraph of the end".

Note: this feature is currently in BETA testing and does not guarantee accurate and efficient searches. The first search of an anime will generally take some time, but the results will be automatically cached. The second search for the same anime will be much faster thanks to the cache design of the database system. 


***

# Retrieve by genre, year, score 
- Function: `.search_anime()`

AnilistPython version 0.1.1 has initialized support for anime search given the genre, year, and/or score of the anime. 

```python
from AnilistPython import Anilist
anilist = Anilist()

ani_list = anilist.search_anime(genre=['Action', 'Adventure', 'Drama'], year=['2016', '2019'], score=range(80, 95))

ani_list_2 = anilist.search_anime(genre='action', year='2016', score=80)
```
The `ani_list` will contain a list of dictionaries with anime data given the following restrictions:
- **Genre** must contain:      Action, Adventure, and Drama
- **Year** must be from:       2016 or 2019
- **Score** must range from:   80 to 95


To only retrieve the IDs, set `id_only` to `True`.
```python
ani_list_2 = anilist.search_anime(genre='action', year='2016', score=80, id_only=True)
```

***

# Retrieve by ID
- Function: `.get_anime_with_id()`

AnilistPython can also retrieve anime data given the ID of the anime from Anilist.co
```python

from AnilistPython import Anilist
anilist = Anilist()

anime_dict = anilist.get_anime_with_id(126830) #Code Geass
```


***

# Get Anime ID
- Function: `.get_anime_id()`

The AnilistPython library also allows the user to retrieve anime ID from Anilist.co.
```python

from AnilistPython import Anilist
anilist = Anilist()

anilist.get_anime_id('no game no life')
```
This will return the anime ID of No Game No Life formatted as an int from Anilist.

***

# Print Anime Info
- Function: `.print_anime_info()`

This feature automatically formats the data retrieved from the anime and displays this information in the terminal. 
```python

from AnilistPython import Anilist
anilist = Anilist()

anilist.print_anime_info('no game no life')
```
Sample Output
```
=========================================== ANIME INFO ===========================================
Name(romaji): No Game No Life
Name(Eng): No Game, No Life
Started Airing On: 4/9/2014
Ended On: 6/25/2014
Cover Image: https://s4.anilist.co/file/anilistcdn/media/anime/cover/medium/nx19815-bIo51RMWWhLv.jpg
Banner Image: https://s4.anilist.co/file/anilistcdn/media/anime/banner/19815.jpg
Airing Format: TV
Airing Status: FINISHED
Total Ep Count: 12
Season: SPRING
Description: <removed in the documentation>
(Source: Anime News Network)
Ave. Score: 78
Genres: ['Adventure', 'Comedy', 'Ecchi', 'Fantasy']
Next Ep Airing Date: None
```

# Anime Dict Keys
The following are keys from the anime dictionary retrieved.
```ruby
#ANIME DICTIONARY KEYS
- name_romaji 
- name_english
- starting_time
- ending_time
- cover_image
- banner_image
- airing_format
- airing_status
- airing_episodes
- season
- desc
- average_score
- genres
- next_airing_ep 
```