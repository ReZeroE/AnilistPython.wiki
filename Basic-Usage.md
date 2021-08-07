# Sample Programs
The following sample programs will demonstrate some of the basic uses of the AnilistPython library and the features that it offers.
- Program 1: Retrieve anime, character, or manga information by name.
- Program 2: Retrieve anime, character, or manga ID by name.
- Program 3: Display anime, character, or manga information in the terminal.
- Program 4: Retrieve a list of anime based on the given genre, season, and/or year restrictions.
- Program 5: Combined usage

## Program One
The following program retrieves the anime, character, and manga information with the given name. The retrieved information takes the form of a dictionary and the **keys** of the dictionary can be found [here](https://github.com/ReZeroE/AnilistPython#how-to-use).
```python
from __init__ import Anilist
anilist = Anilist()

anime_dict = anilist.getAnime('Seraph of the End')
character_dict = anilist.getCharacter('Misaka Mikoto')
manga_dict = anilist.getManga('Aria of the Scarlet Bullet')
```
BETA: The function `.getAnime()` is currently supported by DeepSearch. DeepSearch is a built-in extension that helps AnilistPython to return more accurate search results. Although the DeepSearch module is favorable to use in most cases, it does, however, takes around 15% more time to retrieve the information.
```python
anime_dict = anilist.getAnime('Seraph of the End', deepsearch=True)
```


## Program Two
Similar to program one, this program retrieves the anime, character, and manga's Anilst ID from the given title/name.
The following program retrieves the anime, character, and manga information with the given name. The retrieved information takes the form of a dictionary and the **keys** of the dictionary can be found [here](https://github.com/ReZeroE/AnilistPython#how-to-use).
```python
from __init__ import Anilist
anilist = Anilist()

anime_id= anilist.getAnimeID('Seraph of the End')
character_id = anilist.getCharacterID('Misaka Mikoto')
manga_id = anilist.getMnagaID('Aria of the Scarlet Bullet')

assert isinstance(anime_dict, int)
```

## Program Three
Similar to program one and two, this program uses a built-in function to display all of the anime, character, and manga information in the terminal.
```python
from __init__ import Anilist
anilist = Anilist()

anilist.displayAnimeInfo('Eighty-Six')
anilist.displayCharacterInfo('Milim')
anilist.displayMangaInfo('Owari no Seraph')
```

## Program Four
This program searches up anime that with the given restrictions:
- Genre: Action, Sci-fi, Slice of Life
- Season: Fall
- Year: 2019 and 2020
```python
# Pending edits
```
