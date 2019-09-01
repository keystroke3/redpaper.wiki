# Usage
Once the installation is complete, you can use Redpaper in two ways, with command mode and with  
and with interactive shell.

## Command Line Mode (CLI)
You can run the redpaper command with arguments to perform tasks The list of arguments can be
listed by  
running `redpaper -h` or `redpaper --help` The arguments are:  
```  -h, --help            show this help message and exit
  -d, --download        Downloads new wallpapers
  -c, --change          sets a wallpaper without downloading new ones
  -a, --all             Download new wallpapers and set one of them
  -l NUMBER, --limit NUMBER
                        Number of wallpapers to look for. Default = 1
  -R, --any             Sets a random wallpaper form all the downloads
  -r, --recent          Sets a random wallpaper from recent downloads
  -p PATH, --path PATH  Sets the path where wallpapers are downloaded. The
                        path has to be in quotes
  -i IMAGE_PATH, --image IMAGE_PATH
                        Sets a user specified image as wallpaper. Path has to
                        be in quotes
  -s, --settings        change settings permanently
  -b, --back            Sets the previous image as wallpaper
```
## Interactive mode (TUI)
You can also run redpaper in interactive mode, that does not involve typing commands.  
To actaivate this mode, simply run redpaper without any arguments to bring it up.  
The main menu will come up as shown below:  

### Main Menu

You can then select the action you wish to perform and the options will change depending  
on your choices. For example, selecting 1 as the option will begin downloading the wallpapers:  
This is the basic usage of the program. You can look at the settings to edit the behavior  
of the program.

### settings
Keep in mind that  these settings will be ignored when the alternative value is passed as an arguemnt in command mode.  
The behavior of the program can be slightly modified by the user. Currently, there are only  
 a few changes that can be made. The settings are:

* Change the wallpaper download location:
  By default, downloaded wallpapers are stored in the `$HOME/Pictures/Redpaper`  
  If you wish to change, you can use the interactive mode to edit it.  
  The path must be of the form `/path/to/dir`. It must be absolute. I.e, not `~/path/to/dir`  
  If the path is not part of $HOME, then you may need to start the settings editor with root  
  privileges for the directory to be writable.  

* Wallpaper selection method:
* This part directs the program on what method it should use to select images to be set as wallpapers.  
* The methods can be:
  * Sequential - the wallpapers from the last download session will be selected one after the other  
    in the order which they were downloaded.The new selection is done with every run of the change run.

  * Random - The wallpapers from the last download session will be selected at random.  
    Note that this may result in a wallpaper being selected several times in a row.

  * Random any - Any of the previously downloaded wallpapers will be selected. Any other.  
    Depending on the number of previous downloads,this is less likely to result in selection  
    of the same wallpaper several times.

* Download limit.
  The Reddit API can take many requests, but I chose to limit the maximum to 100 because  
  I thought this is a sufficient enough number. The user can set their own limit so long  
  as it is between 1 and 100.  

This wiki will be updated when there are new changes.