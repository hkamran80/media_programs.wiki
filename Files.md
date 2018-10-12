### `metadata`
* Setup:    
    1. Download or clone this repository to your computer.
    2. Download [`handycode`](https://github.com/hkamran80/handycode/blob/master/handycode.py) and [`AtomicParsley`](https://sourceforge.net/projects/atomicparsley/files/atomicparsley/AtomicParsley%20v0.9.0/)
          * If you are on macOS, move the `AtomicParsley` file to `/usr/local/bin/`
    3. Open the `metadataplus.py`, `mp_func.py`, and `mediaindex.py` files.
    4. In `metadataplus.py`, edit the `base_directory` variable. Change this to the base directory of where you categorize your `.MP4`s.
          * For example: `/Users/{YOUR_USERNAME_HERE}/Documents/video`
    5. In `mp_func.py`: edit the `artwork_directory` variable to be the location where you store all your artwork.
          * For example: `/Users/{YOUR_USERNAME_HERE}/Documents/artwork/tvshows`
    6. For every show you want to categorize, you will need the show's name and the season number. Then fill out the `artwork` dictionary like the example.
          * Example: `artwork = {"{SHOW_NAME (no spaces/special characters)}_S{SEASON NUMBER}":"{}/{ARTWORK}.jpg".format(artwork_directory)}`
          * Repeat as needed
    7. In `mediaindex.py`: edit the `metadata_directory` variables. The `root_directory` variable MUST be set to the location of your 

* `metadataplus.py`:    
  * Language: Python 3    
  * Platforms Tested: macOS    
  * Dependencies: [`handycode`](https://github.com/hkamran80/handycode/blob/master/handycode.py)    
  * Non-Python Dependencies: [`AtomicParsley`](https://sourceforge.net/projects/atomicparsley/files/atomicparsley/AtomicParsley%20v0.9.0/) in `/usr/local/bin/` (if macOS)    
  * Description: This is Metadata+, the program to add metadata to TV shows.    