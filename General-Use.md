## General Use

AniList Python library (anilist.co APIv2 wrapper) that allows you to **easily search up and retrieve anime, manga, animation studio, and character information.** 

**Step One:** Library Installation
``` python
pip install AnilistPython==0.1.0
```
**Step Two:** Instance Creation
```python
from AnilistPython import Anilist
anilist = Anilist()
```
**Step Three**: Basic Usage

Starting off, there are a set of commands optimized for auto json parsing. Currently, they are only available for anime, characters, and manga. All of the following functions uses Anilist's new GraphQL API.
```python
# ANIME
anilist.getAnime("Code Geass")                 # returns a dictionary with anime info 
anilist.getAnimeID("ReZero")                   # returns Re:Zero's ID on Anilist
anilist.displayAnimeInfo("Madoka Magica")      # prints all information regarding the anime Madoka Magica

#CHARACTER
anilist.getCharacter("Emilia")                 # returns a dictionary containing the info about Emilia-tan 
anilist.getCharacterID("Milim")                # returns character Milim's ID on Anilist
anilist.displayCharacterInfo("Misaka Mikoto")  # prints all information regarding the character Misaka Mikoto 

# MANGA
anilist.getManga("Seraph of the End")          # returns a dictionary with anime info
anilist.getMangaID("Tearmoon Empire")          # returns Tearmoon Empire's ID on Anilist (manga)
anilist.displayMangaInfo("Tensei Slime")      # prints all information regarding the manga Tensei Slime
```
Once the commands above are executed, the program will automatically search and retrieve the request information. When multiple targets are found, ***three** results will be shown in the terminal. Pick your desired character to retrieve their information. (If you only wish to retrieve the data of the first result, please head to the Bot Support page).

```ruby
>> anilist.getCharacter("Magica Madoka")

1. Madonna (Movie)
2. Mahou Shoujo Madoka☆Magica
3. Hanoka
Please select the anime that you are searching for in number: <enter 1, 2, or 3>
```

For retrieved dictionaries from by using `.getAnime()`, `.getCharacter()`, or `.getManga()`, the data would have been parsed and reformatted into more readable and easily accessible json objects. The **keys** to the correspounding dictionaries are as follows:
```ruby
#ANIME DICTIONARY KEYS        #CHARACTER DICTIONARY KEYS        #MANGA DICTIONAY KEYS
- name_romaji                 - first_name                      - name_romaji
- name_english                - last_name                       - name_english
- starting_time               - native_name                     - starting_time
- ending_time                 - desc                            - ending_time
- cover_image                 - image                           - cover_image
- banner_image                                                  - banner_image
- airing_format                                                 - release_format
- airing_status                                                 - release_status
- airing_episodes                                               - chapters
- season                                                        - volumes
- desc                                                          - desc
- average_score                                                 - average_score
- genres                                                        - mean_score
- next_airing_ep                                                - genres
```
One simple example would be:
```crystal
>>> extracted_data = anilist.getAnime("Tensei Slime")     # retrieves dictionary containing anime data
>>> print(extracted_data["name_romaji"])                      # applies the key "name_romaji"
Tensura Nikki: Tensei Shitara Slime Datta Ken                 # Ta-Da!
```

## Sample Program
Sample program that searches up "Sakurasou no Pet na Kanojo". Feel free to copy-paste this into a .py file to test it out!
```python
from AnilistPython import Anilist                            
anilist = Anilist()                                          

data = anilist.getAnime("Sakurasou")                      

print("Anime Title (Romaji): {name_romaji}".format(**data))   
print("Starting Date: {starting_time}".format(**data))        
print("Ending Date: {ending_time}".format(**data))            
```









