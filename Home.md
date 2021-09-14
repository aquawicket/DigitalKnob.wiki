### Option1. ( Use the DKBuilder executable ) DISCONTINUED <br>
[DKBuilder_window32.exe](https://github.com/aquawicket/DKBinaries/raw/master/DKBuilder_windows32.exe) <br><br>
[DKBuilder_window64.exe](https://github.com/aquawicket/DKBinaries/raw/master/DKBuilder_windows64.exe) <br><br>
[DKBuilder_mac64](https://github.com/aquawicket/DKBinaries/raw/master/DKBuilder_mac64) <br><br>
[DKBuilder_linux32](https://github.com/aquawicket/DKBinaries/raw/master/DKBuilder_linux32) <br><br>
[DKBuilder_linux64](https://github.com/aquawicket/DKBinaries/raw/master/DKBuilder_linux64) <br><br>
[DKBuilder_raspberry32](https://github.com/aquawicket/DKBinaries/raw/master/DKBuilder_raspberry32) <br><br>

### Option2. ( Use a Build Script ) 
[Build_win32.bat](https://github.com/aquawicket/DigitalKnob/raw/master/DKApps/DKBuilder/Build_win32.bat) <br><br>
[Build_win64.bat](https://github.com/aquawicket/DigitalKnob/raw/master/DKApps/DKBuilder/Build_win64.bat) <br><br>
[Build_mac64.bat](https://github.com/aquawicket/DigitalKnob/raw/master/DKApps/DKBuilder/Build_mac64.bat) <br><br>
[Build_linux32.bat](https://github.com/aquawicket/DigitalKnob/raw/master/DKApps/DKBuilder/Build_linux32.bat) <br><br>
[Build_linux64.bat](https://github.com/aquawicket/DigitalKnob/raw/master/DKApps/DKBuilder/Build_linux64.bat) <br><br>
[Build_raspberry32.bat](https://github.com/aquawicket/DigitalKnob/raw/master/DKApps/DKBuilder/Build_raspberry32.bat) <br><br>

### Option3. ( Use CMake )

You'll need to clone the repository to your drive and download CMake 3.10 or above. <br>
**Windows**<br>
`git clone https://github.com/aquawicket/DigitalKnob.git /home/"$USER"/digitalknob/DK`<br>
`cd /home/"$USER"/digitalknob/DK`<br>
`git checkout -- .`<br>
`git pull origin master`<br>

**Linux and Osx**<br>
`git clone https://github.com/aquawicket/DigitalKnob.git C:\Users\%USERNAME%\digitalknob\DK`<br>
`cd C:\Users\%USERNAME%\digitalknob\DK`<br>
`git checkout -- .`<br>
`git pull origin master`<br>



<br>
<br>

****NOTE****
Sometimes windows fails to create short path names for directories. DK requires short path names. <br>
[how-to-force-short-name-8dot3-generation](http://superuser.com/questions/681330/how-to-force-short-name-8dot3-generation) <br>
You may need "unlocker" if the folders are locked. <br>
[File unlocker](http://filehippo.com/download_unlocker) <br>