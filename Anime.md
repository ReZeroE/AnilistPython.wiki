# Retrieve by name
- Function: `.get_anime()`

AnilistPython offers the ability to retrieve the anime information when given the name of the anime. The name of the anime does not have to be exactly accurate (the search engine will automatically resolve this). 

```python
from AnilistPython import Anilist
anilist = Anilist()

anime_dict = anilist.get_anime('Seraph of the End')
```


**Manually Select Result:** The function `.get_anime()` allows to user to select which of the top three search results should be retrieved. (`manual_select` is set to `False` by default)

```python
anime_dict = anilist.get_anime('Seraph of the End', manual_select=True)
```


**Deepsearch Feature:** The function `.get_anime()` is currently supported by DeepSearch. DeepSearch is a built-in extension that helps AnilistPython to return more accurate search results. Although the DeepSearch module is favorable to use in most cases, it does, however, take around 15% more time to retrieve the information.
```python
anime_dict = anilist.get_anime('Seraph of the End', deepsearch=True)
```

# Retrieve by genre, year, and/or score 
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

# Retrieve by ID
- Function: `.get_anime_with_id()`

AnilistPython can also retrieve anime data given the ID of the anime from Anilist.co
```python

from __init__ import Anilist
anilist = Anilist()

anime_dict = anilist.get_anime_with_id(126830) #Code Geass


```
