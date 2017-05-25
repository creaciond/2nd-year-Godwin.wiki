# Godwin's Law in vk.com
Welcome to the repository of _Godwin's Law in vk.com_! This is my 2nd bachelor's year thesis, written in Python. Feel free to comment on the repo or the results via email ([dmmaksimova@edu.hse.ru](mailto:dmmaksimova@edu.hse.ru)).

## How this repo works
### General algorithm
1. Posts and comments are being retrieved via VK API, that's done in `01_metadata-and-posts.py` and `02_get-data-from-json.py`. 
2. For those who might want to skip this — `.tsv`-files can be found on the [Google Drive](https://drive.google.com/drive/folders/0ByKwDDZBrG9HUDNVbTJUM0RpYjA).
3. File contents are being searched for Nazi mentions. For that with regular expressions, please take a look at `03_godwins-law-cases.py`. The resulting file [is also in the repository](https://github.com/creaciond/2nd-year-Godwin/blob/master/data/Godwins_lines.tsv).
4. For the resulting file, we search for information about users, this is done in `04_info-users.py`.
5. Visualisations are being made in `05_graphics.py`.

All the code can be run from a single file, `main-code-assemble.py`. It consists of commands to the command line which are executed in the order as they are in the file.
### Folders and their contents
* `data` folder — link to the Google Drive folder with all the data and a file with all the lines which turn out to be a Godwin's law case.
* `results` folder — `.png` files with graphic representations of Godwin's law cases depending on a sociolinguistic feature like sex, age, town or anything.
* `memos` — general notes on how VK API works, in Russian.
