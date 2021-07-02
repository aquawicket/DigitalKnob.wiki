1. Download DKBuilder.exe <br>
     https://github.com/aquawicket/DKBinaries/raw/master/DKBuilder.exe <br><br>

     "If the program simply fails to open, please notify me so we can fix it" - aquawicket@hotmail.com

###"DKBuilder.exe opened successfully :D"<br>
* Update the repository
* Choose android32
* Build DKSDLOS

If everything built successfully...

###Installing Android Studio
* Download and install [Android Studio 2.1.1](https://developer.android.com/studio/index.html)
* Open SDK Manager -> "Configure->SDK Manager"
* Install Android 4.0.3

###Importing application
* Open Android Studio and "Import project (Eclipse ADT,Gradle, etc.)"
![](http://digitalknob.com/images/AndroidStudio211.png)

* Select "C:\digitalknob\DKApps\DKSDLOS\android32\Release"
![](http://DigitalKnob.com/images/AndroidStudio211-pick_app.png)

Rename the folder...
![](http://DigitalKnob.com/images/AndroidStudioRename.png)

Everything will import and you will get some errors..
* "NDK integration is deprecated in the current plugin"...   
* click the blue text to apply the fix..
* "Android NDK location is not specified"
* click the blue text "Select NDK"
* Select valid NDK path
* "C:\android-ndk-r10d"...  OK
* In Android Studio..  goto GradleScripts>build.gradle(Module:app)
* inside android {...}, add 
`sourceSets {`
        `main {`
            `jni.srcDirs = []`
        `}`
    `}`
* copy "C:\digitalknob\DKApps\DKSDLRocket\android32\Release\libs\armeabi-v7a\libSDL2.so" into the apps "jniLibs/armeabi-v7a folder"
* build the app with your phone connected ;)



**NOTE**
Sometimes windows fails to create short path names for directories. DK requires short path names.
http://superuser.com/questions/681330/how-to-force-short-name-8dot3-generation
You may need "unlocker" if the folders are locked.
http://filehippo.com/download_unlocker/