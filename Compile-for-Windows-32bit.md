Compile DigitalKnob for Windows 32bit
-------------------------------------

1. Download DKApp.exe <br>
     http://DigitalKnob.com/Download/DKApp.exe <br>
     "This is a portable exe and all package assets will be deployed into a /DKApp folder in the same path as the executable. If the program simply fails to open, please notify me so we can fix it" - aquawicket@hotmail.com

###"DKApp.exe opened successfully :D"<br>
1. type "dkadmin" on the keyboard ;)
2. click (Refresh) ![](http://www.digitalknob.com/Images/svn.png) <br>
3. click (Svn Update) ![](http://www.digitalknob.com/Images/svnupdate.png) <br>
"allow DKApp to attempt to install tools and do the svn update"

"this will create a directory on your C:/ drive...   c:/digitalknob"
"the repository will be downloaded to this folder"
when done.. <br>

"in DKApp..." <br>
4. Select the OS (WIN32) - "second box" <br>
5. Click libraries icon, (Build All Libraries) <br>

"This will download and compile all libraries..   any errors should be reported, aquawicket@hotmail.com"

     "debugging and fixing of this program takes place here"

"If all libraries compile" <br>
6. Select App (DKApp) - "first box" <br>
7. Press (Play) - (Build App)

     "debugging and fixing of this program takes place here as well"

If we got past all those steps, you should have been able to build all of the libraries and DKApp 
yourself. Now, we try to build all of the tests. 

      *TODO: "finish this tutorial


**NOTE**
Sometimes windows fails to create short path names for directories. DK requires short path names.
http://superuser.com/questions/681330/how-to-force-short-name-8dot3-generation
You may need "unlocker" if the folders are locked.
http://filehippo.com/download_unlocker/

