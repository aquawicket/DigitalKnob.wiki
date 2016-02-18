DKApp should compile on Mac. Testing and development for OSX/iOS are a little behind. my mac crashed :(

Here are the step by step instruction and commands to get each tool for the toolchain and compiling of each libraries. The libraries necessary for DKApp are working, but untested. 


MAC OSX install
---------------

OSX 10.10.1 (Yosemity) 

*MACPORTS
* install MacPorts https://www.macports.org/install.php

*SUBVERSION
* sudo port install subversion
* cd Desktop
* svn checkout https://github.com/aquawicket/DigitalKnob/trunk/ digitalknob

*XCODE
* https://developer.apple.com/downloads/
* install XCode 6.1
* run XCode to finish setting up environment 

*CMAKE
* install CMake http://DigitalKnob.com/Download/Tools/cmake-3.4.0-rc1-Darwin-x86_64.dmg
* sudo port install cmake

*GIF
* download http://digitalknob.com/Download/Libs/giflib-5.1.1.tar.gz
* extract to 3rdParty and rename to gif 
* copy /3rdParty/_patches_/gif into gif
* cd into 3rdParty/gif and copy paste full command
mkdir mac; cd mac; mkdir Debug; cd Debug; \
../../configure --disable-shared --enable-static; \
make; \
cd ../; mkdir Release; cd Release; \
../../configure --disable-shared --enable-static; \
make

*ZLIB
* download http://digitalknob.com/Download/Libs/zlib128.zip
* extract to 3rdParty and rename to zlib
* copy /3rdParty/_patches_/zlib into zlib
* cd into 3rdParty/zlib and copy paste full command
mkdir mac; cd mac; \
cmake -G "Xcode" /Users/"username"/Desktop/digitalknob/3rdParty/zlib; \
xcodebuild -target zlibstatic -configuration Debug build; \
xcodebuild -target zlibstatic -configuration Release build

*FREETYPE
* download http://digitalknob.com/Download/Libs/freetype-2.5.5.tar.gz
* extract to 3rdParty and rename to freetype
* copy /3rdParty/_patches_/freetype into freetype
* cd into 3rdParty/freetype and copy paste full command
mkdir mac; cd mac; \
cmake -G "Xcode" /Users/"username"/Desktop/digitalknob/3rdParty/freetype; \
xcodebuild -target freetype -configuration Debug build; \
xcodebuild -target freetype -configuration Release build

*PNG
* download http://digitalknob.com/Download/Libs/libpng-1.7.0beta34.tar.gz
* extract to 3rdParty and rename to png
* copy /3rdParty/_patches_/png into png
* cd into 3rdParty/png and copy paste full command
mkdir mac; cd mac; \
cmake -G "Xcode" \
-DCMAKE_C_FLAGS="-I/Users/"username"/Desktop/digitalknob/3rdParty/zlib/mac" \
-DPNG_SHARED=OFF \
-DPNG_TESTS=OFF \
-DZLIB_INCLUDE_DIR=/Users/"username"/Desktop/digitalknob/3rdParty/zlib \
-DZLIB_LIBRARY=/Users/"username"/Desktop/digitalknob/3rdParty/zlib/mac/Release/libz.a \
/Users/"username"/Desktop/digitalknob/3rdParty/png; \
xcodebuild -target png17_static -configuration Debug build; \
xcodebuild -target png17_static -configuration Release build

*JPEG
* download http://digitalknob.com/Download/Libs/jpegsr6b.zip
* extract to 3rdParty and rename to jpeg
* copy /3rdParty/_patches_/jpeg into jpeg
* cd into 3rdParty/jpeg and copy paste full command
mkdir mac; cd mac; \
cmake -G "Xcode" /Users/"username"/Desktop/digitalknob/3rdParty/jpeg; \
xcodebuild -target jpeg-static -configuration Debug build; \
xcodebuild -target jpeg-static -configuration Release build

*TIFF
* download http://digitalknob.com/Download/Libs/tiff-4.0.3.zip
* extract to 3rdParty and rename to tiff
* copy /3rdParty/_patches_/zlib into tiff
* cd into 3rdParty/tiff and copy paste full command
mkdir mac; cd mac; \
cmake -G "Xcode" /Users/"username"/Desktop/digitalknob/3rdParty/tiff; \
xcodebuild -target tiff-static -configuration Debug build; \
xcodebuild -target tiff-static -configuration Release build

*OPENSSL
* TODO

*CURL
* download http://digitalknob.com/Download/Libs/curl-7.34.0.zip
* extract to 3rdParty and rename to curl
* copy /3rdParty/_patches_/curl into curl
* cd into 3rdParty/curl and copy paste full command
mkdir mac; cd mac; \
cmake -G "Xcode" \
-DCMAKE_C_FLAGS="-I/Users/"username"/Desktop/digitalknob/3rdParty/zlib/mac" \
-DBUILD_CURL_EXE=OFF \
-DBUILD_CURL_TESTS=OFF \
-DCMAKE_USE_OPENSSL=OFF \
-DCURL_STATICLIB=ON \
-DCURL_DISABLE_LDAP=ON \
-DZLIB_INCLUDE_DIR=/Users/"username"/Desktop/digitalknob/3rdParty/zlib \
-DZLIB_LIBRARY=/Users/"username"/Desktop/digitalknob/3rdParty/zlib/mac/Release/libz.a \
/Users/"username"/Desktop/digitalknob/3rdParty/curl; \
xcodebuild -target libcurl -configuration Debug build; \
xcodebuild -target libcurl -configuration Release build

*BOOST
* download http://digitalknob.com/Download/Libs/boost_1_57_0.zip
* extract to 3rdParty and rename to boost
* copy /3rdParty/_patches_/boost into boost
* cd into 3rdParty/boost and copy paste full command
sudo ./bootstrap.sh; \
sudo ./bjam --toolset=darwin link=static variant=debug runtime-debugging=on runtime-link=static --threading=multi --with-thread --with-chrono --with-date_time --with-regex --with-filesystem --stagedir=/Users/"username"/Desktop/digitalknob/3rdParty/boost/mac/Debug; \
sudo ./bjam --toolset=darwin link=static variant=release runtime-debugging=off runtime-link=static --threading=multi --with-thread --with-chrono --with-date_time --with-regex --with-filesystem --stagedir=/Users/"username"/Desktop/digitalknob/3rdParty/boost/mac/Release

*PUGIXML
* download http://digitalknob.com/Download/Libs/pugixml-1.6.zip
* extract to 3rdParty and rename to pugixml

*OSG
* download http://digitalknob.com/Download/Libs/OpenSceneGraph-3.4.0.zip
* extract to 3rdParty and rename to OpenSceneGraph
* copy /3rdParty/_patches_/OpenSceneGraph into OpenSceneGraph
* cd into 3rdParty/OpenSceneGraph and copy paste commands

mkdir mac

cd mac

cmake -G "Xcode"
-DCMAKE_CXX_FLAGS="-I/Users/"username"/Desktop/digitalknob/DKPlugins/3rdParty/zlib/mac 
-I/Users/"username"/Desktop/digitalknob/DKPlugins/3rdParty/png/mac 
-I/Users/"username"/Desktop/digitalknob/DKPlugins/3rdParty/tiff/mac 
-I/Users/"username"/Desktop/digitalknob/DKPlugins/3rdParty/jpeg/mac" 
-DCMAKE_OSX_ARCHITECTURES="i386;x86_64"
-DBUILD_OSG_APPLICATIONS=OFF 
-DDYNAMIC_OPENTHREADS=OFF 
-DDYNAMIC_OPENSCENEGRAPH=OFF 
-DOSG_GL_DISPLAYLISTS_AVAILABLE=OFF 
-DOSG_GL_MATRICES_AVAILABLE=ON 
-DOSG_GL_VERTEX_FUNCS_AVAILABLE=ON 
-DOSG_GL_VERTEX_ARRAY_FUNCS_AVAILABLE=ON 
-DOSG_GL_FIXED_FUNCTION_AVAILABLE=ON 
-DOSG_CPP_EXCEPTIONS_AVAILABLE=ON 
-DOSG_GL1_AVAILABLE=ON 
-DOSG_GL2_AVAILABLE=ON 
-DOSG_GL3_AVAILABLE=OFF 
-DOSG_GLES1_AVAILABLE=OFF 
-DOSG_GLES2_AVAILABLE=OFF 
-DOSG_GL_LIBRARY_STATIC=OFF 
-DOSG_MSVC_VERSIONED_DLL=OFF 
-DOSG_USE_QT=OFF 
-DCURL_INCLUDE_DIR=/Users/"username"/Desktop/digitalknob/DKPlugins/3rdParty/curl/include 
-DCURL_LIBRARY=/Users/"username"/Desktop/digitalknob/DKPlugins/3rdParty/curl/mac/lib/Release/libcurl.a 
-DFREETYPE_INCLUDE_DIR_freetype2=/Users/"username"/Desktop/digitalknob/DKPlugins/3rdParty/freetype/include 
-DFREETYPE_INCLUDE_DIR_ft2build=/Users/"username"/Desktop/digitalknob/DKPlugins/3rdParty/freetype/include 
-DFREETYPE_LIBRARY=/Users/"username"/Desktop/digitalknob/DKPlugins/3rdParty/freetype/mac/Release/libfreetype.a 
-DJPEG_INCLUDE_DIR=/Users/"username"/Desktop/digitalknob/DKPlugins/3rdParty/jpeg 
-DJPEG_LIBRARY=/Users/"username"/Desktop/digitalknob/DKPlugins/3rdParty/jpeg/mac/Release/libjpeg-static.a 
-DTIFF_INCLUDE_DIR=/Users/"username"/Desktop/digitalknob/DKPlugins/3rdParty/tiff/libtiff 
-DTIFF_LIBRARY=/Users/"username"/Desktop/digitalknob/DKPlugins/3rdParty/tiff/mac/Release/libtiff-static.a 
-DZLIB_INCLUDE_DIR=/Users/"username"/Desktop/digitalknob/DKPlugins/3rdParty/zlib 
-DZLIB_LIBRARY=/Users/"username"/Desktop/digitalknob/DKPlugins/3rdParty/zlib/mac/Release/libz.a 
-DPNG_LIBRARY=/Users/"username"/Desktop/digitalknob/DKPlugins/3rdParty/png/mac/Release/libpng17.a 
-DPNG_LIBRARY_DEBUG=/Users/"username"/Desktop/digitalknob/DKPlugins/3rdParty/png/mac/Debug/libpng17d.a 
-DPNG_PNG_INCLUDE_DIR=/Users/"username"/Desktop/digitalknob/DKPlugins/3rdParty/png 
-DGIFLIB_INCLUDE_DIR=/Users/"username"/Desktop/digitalknob/DKPlugins/3rdParty/gif/lib 
-DGIFLIB_LIBRARY=/Users/"username"/Desktop/digitalknob/DKPlugins/3rdParty/gif/mac/Release/lib/.libs/libgif.a 
-DBoost_INCLUDE_DIR="" 
/Users/"username"/Desktop/digitalknob/DKPlugins/3rdParty/OpenSceneGraph

xcodebuild -configuration Debug build

xcodebuild -configuration Release build

*ROCKET
* download http://digitalknob.com/Download/3rdParty/libRocket-master.zip
* extract to 3rdParty and rename to rocket
* copy /3rdParty/_patches_/rocket into rocket
* cd into 3rdParty/rocket and copy paste full command
mkdir mac; cd mac; \
cmake -G "Xcode" \
-DBUILD_SHARED_LIBS=OFF \
-DFREETYPE_INCLUDE_DIR_freetype2=/Users/"username"/Desktop/digitalknob/3rdParty/freetype/include \
-DFREETYPE_INCLUDE_DIR_ft2build=/Users/"username"/Desktop/digitalknob/3rdParty/freetype/include \
-DFREETYPE_LIBRARY=/Users/"username"/Desktop/digitalknob/3rdParty/freetype/mac/Release/libfreetype.a \
/Users/"username"/Desktop/digitalknob/3rdParty/rocket; \
xcodebuild -configuration Debug build; \
xcodebuild -configuration Release build

*BZIP2
* download http://digitalknob.com/Download/Libs/bzip2-1.0.6.tar.gz
* extract to 3rdParty and rename to bzip2
* copy /3rdParty/_patches_/bzip2 into bzip2
* copy path,  /bzip2 to /bzip2/mac/
* cd 3rdParty/bzip2/mac
* make

*XZ
* download http://digitalknob.com/Download/Libs/xz-5.2.0.tar.gz
* extract to 3rdParty and rename to xz
* copy /3rdParty/_patches_/xz into xz
* cd into 3rdParty/OpenSceneGraph and copy paste full command
mkdir mac; cd mac; mkdir Debug; cd Debug; \
../../configure --disable-shared --enable-static; \
make; \
cd ../; mkdir Release; cd Release; \
../../configure --disable-shared --enable-static; \
make

*ARCHIVE
* download http://digitalknob.com/Download/Libs/libarchive-master.zip
* extract to 3rdParty and rename to archive
* copy /3rdParty/_patches_/archive into archive
* cd into 3rdParty/archive and copy paste full command
mkdir mac; cd mac; \
cmake	 -G "Xcode" \
-DCMAKE_C_FLAGS="-I/Users/"username"/Desktop/digitalknob/3rdParty/zlib/mac" \
-DBUILD_TESTING=OFF \
-DENABLE_TEST=OFF \
-DENABLE_ACL=OFF \
-DENABLE_CPIO=OFF \
-DENABLE_CNG=OFF \
-DENABLE_ICONV=OFF \
-DENABLE_NETTLE=OFF \
-DENABLE_OPENSSL=OFF \
-DENABLE_TAR=ON \
-DENABLE_XATTR=OFF \
-DLIBXML2_INCLUDE_DIR="" \
-DLIBXML2_LIBRARIES="" \
-DLIBXML2_XMLLINT_EXECUTABLE="" \
-DLZO2_INCLUDE_DIR="" \
-DLZO2_LIBRARY="" \
-DEXPAT_INCLUDE_DIR="" \
-DEXPAT_LIBRARY="" \
-DICONV_INCLUDE_DIR="" \
-DZLIB_INCLUDE_DIR=/Users/"username"/Desktop/digitalknob/3rdParty/zlib \
-DZLIB_LIBRARY=/Users/"username"/Desktop/digitalknob/3rdParty/zlib/mac/Release/libz.a \
-DLZMA_INCLUDE_DIR=/Users/"username"/Desktop/digitalknob/3rdParty/xz/src/liblzma/api \
-DLZMA_LIBRARY=/Users/"username"/Desktop/digitalknob/3rdParty/xz/mac/Release/src/liblzma/.libs/liblzma.a \
-DBZIP2_INCLUDE_DIR=/Users/"username"/Desktop/digitalknob/3rdParty/bzip2 \
-DBZIP2_LIBRARY_DEBUG=/Users/"username"/Desktop/digitalknob/3rdParty/bzip2/mac/libbz2.a \
-DBZIP2_LIBRARY_RELEASE=/Users/"username"/Desktop/digitalknob/3rdParty/bzip2/mac/libbz2.a \
/Users/"username"/Desktop/digitalknob/3rdParty/archive; \
xcodebuild -target archive_static -configuration Debug build; \
xcodebuild -target archive_static -configuration Release build

*OPENAL
* download http://digitalknob.com/Download/Libs/openal-1.15.1.zip
* extract to 3rdParty and rename to openal
* copy /3rdParty/_patches_/openal into openal
* cd into 3rdParty/openal and copy paste full command
mkdir mac; cd mac; \
cmake  -G "Xcode" \
-DCMAKE_OSX_ARCHITECTURES="x86_64" \
-DLIBTYPE=STATIC \
-DEXAMPLES=OFF \
-DFORCE_STATIC_VCRT=ON \
/Users/"username"/Desktop/digitalknob/3rdParty/openal; \
xcodebuild -target openal -configuration Debug build; \
xcodebuild -target openal -configuration Release build

*FREEALUT
* download http://digitalknob.com/Download/Libs/freealut-1.1.0-src.zip
* extract to 3rdParty and rename to freealut
* copy /3rdParty/_patches_/freealut into freealut
* cd into 3rdParty/freealut and copy paste full command
mkdir mac; cd mac; \
cmake  -G "Xcode" \
-DOPENAL_INCLUDE_DIR=/Users/"username"/Desktop/digitalknob/3rdParty/openal/include \
-DOPENAL_LIB_DIR=/Users/"username"/Desktop/digitalknob/3rdParty/openal/mac \
/Users/"username"/Desktop/digitalknob/3rdParty/freealut; \
xcodebuild -configuration Debug build; \
xcodebuild -configuration Release build

*OGG
* download http://digitalknob.com/Download/Libs/libogg-1.3.2.zip
* extract to 3rdParty and rename to ogg
* copy /3rdParty/_patches_/ogg into ogg
* cd into 3rdParty/ogg and copy paste full command
mkdir mac; cd mac; mkdir Debug; cd Debug; \
../../configure --disable-shared --enable-static --build=x86_64; \
make; \
cd ../; mkdir Release; cd Release; \
../../configure --disable-shared --enable-static --build=x86_64; \
make; \
sudo make install

*VORBIS
* download http://digitalknob.com/Download/Libs/libvorbis-1.3.5.zip
* extract to 3rdParty and rename to vorbis
* copy /3rdParty/_patches_/vorbis into vorbis
* cd into 3rdParty/archive and copy paste full command
mkdir mac; cd mac; mkdir Debug; cd Debug; \
../../configure --disable-shared --enable-static --build=x86_64 --with-ogg-libraries=/Users/"username"/Desktop/digitalknob/3rdParty/ogg/mac/Debug/src/.libs --with-ogg-includes=/Users/"username"/Desktop/digitalknob/3rdParty/ogg/include; \
make; \
cd ../; mkdir Release; cd Release; \
../../configure --disable-shared --enable-static --build=x86_64 --with-ogg-libraries=/Users/"username"/Desktop/digitalknob/3rdParty/ogg/mac/Release/src/.libs --with-ogg-includes=/Users/"username"/Desktop/digitalknob/3rdParty/ogg/include; \
make

*OSGAUDIO
* download http://digitalknob.com/Download/Libs/osgaudio-master.zip
* extract to 3rdParty and rename to osgAudio
* copy /3rdParty/_patches_/osgAudio into osgAudio
* cd into 3rdParty/osgAudio and copy paste full command
mkdir mac; cd mac; \
cmake  -G "Xcode" \
-DCMAKE_CXX_FLAGS="-I/Users/"username"/Desktop/digitalknob/3rdParty/openal/include -I/Users/"username"/Desktop/digitalknob/3rdParty/freealut/include" \
-DOSGInstallType="Source And Build Tree" \
-DOSGBuildRoot=/Users/"username"/Desktop/digitalknob/3rdParty/OpenSceneGraph/mac \
-DOSGSourceRoot=/Users/"username"/Desktop/digitalknob/3rdParty/OpenSceneGraph \
-DALUT_INCLUDE_DIR=/Users/"username"/Desktop/digitalknob/3rdParty/freealut/include \
-DALUT_LIBRARY=/Users/"username"/Desktop/digitalknob/3rdParty/freealut/mac/Release/libalut_static.a \
-DALUT_LIBRARY_DEBUG=/Users/"username"/Desktop/digitalknob/3rdParty/freealut/mac/Debug/libalut_static.a \
-D0_BUILD_EXAMPLES_OALPP=OFF \
-D0_BUILD_EXAMPLES_OSGAUDIO=OFF \
-D0_BUILD_EXAMPLES_OSGAUDIO_LOWLEVEL=OFF \
-D0_ENABLE_SUBSYSTEM_OPENAL=ON \
-D0_ENABLE_SUBSYSTEM_FMOD=OFF \
-DFMOD_INCLUDE_DIR="" \
-DFMOD_LIBRARY="" \
-DOSGAUDIO_INSTALL_DATA=OFF \
-DOPENAL_INCLUDE_DIR=/Users/"username"/Desktop/digitalknob/3rdParty/openal/include/AL \
-DOPENAL_LIBRARY=/Users/"username"/Desktop/digitalknob/3rdParty/openal/mac/Release/libopenal.a \
-DOGG_INCLUDE_DIR=/Users/"username"/Desktop/digitalknob/3rdParty/ogg/include \
-DOGG_LIBRARY=/Users/"username"/Desktop/digitalknob/3rdParty/ogg/mac/Release/src/.libs/libogg.a \
-DOGG_LIBRARY_DEBUG=/Users/"username"/Desktop/digitalknob/3rdParty/ogg/mac/Debug/src/.libs/libogg.a \
-DVORBIS_INCLUDE_DIR=/Users/"username"/Desktop/digitalknob/3rdParty/vorbis/include \
-DVORBIS_LIBRARY=/Users/"username"/Desktop/digitalknob/3rdParty/vorbis/mac/Release/lib/.libs/libvorbis.a \
-DVORBIS_LIBRARY_DEBUG=/Users/"username"/Desktop/digitalknob/3rdParty/vorbis/mac/Debug/lib/.libs/libvorbis.a \
-DVORBISFILE_INCLUDE_DIR=/Users/"username"/Desktop/digitalknob/3rdParty/vorbis/include \
-DVORBISFILE_LIBRARY=/Users/"username"/Desktop/digitalknob/3rdParty/vorbis/mac/Release/lib/.libs/libvorbisfile.a \
-DVORBISFILE_LIBRARY_DEBUG=/Users/"username"/Desktop/digitalknob/3rdParty/vorbis/mac/Debug/lib/.libs/libvorbisfile.a \
/Users/"username"/Desktop/digitalknob/3rdParty/osgAudio; \
xcodebuild -configuration Debug build; \
xcodebuild -configuration Release build

*RTMIDI
* download http://digitalknob.com/Download/Libs/rtmidi-2.1.0.tar.gz
* extract to 3rdParty and rename to rtmidi
* copy /3rdParty/_patches_/rtmidi into rtmidi
* cd into 3rdParty/rtmidi and copy paste full command
mkdir mac; cd mac; \
cmake  -G "Xcode" \
/Users/"username"/Desktop/digitalknob/3rdParty/rtmidi; \
xcodebuild -target RtMidi -configuration Debug build; \
xcodebuild -target RtMidi -configuration Release build

*OSGWORKS
* download http://digitalknob.com/Download/Libs/osgworks-master.zip
* extract to 3rdParty and rename to osgWorks
* copy /3rdParty/_patches_/osgWorks into osgWorks
* cd into 3rdParty/osgWorks and copy paste full command
mkdir mac; cd mac; \
cmake  -G "Xcode" \
-DOSGInstallType="Source And Build Tree" \
-DOSGBuildRoot="/Users/"username"/Desktop/digitalknob/3rdParty/OpenSceneGraph/mac" \
-DOSGSourceRoot="/Users/"username"/Desktop/digitalknob/3rdParty/OpenSceneGraph" \
-DBUILD_SHARED_LIBS=OFF \
-DOSGWORKS_BUILD_APPS=OFF \
-DOSGWORKS_INSTALL_DATA=OFF \
-DDIRECTINPUT_ARCH_x64=OFF \
-DBoost_INCLUDE_DIR="" \
/Users/"username"/Desktop/digitalknob/3rdParty/osgWorks; \
xcodebuild -configuration Debug build; \
xcodebuild -configuration Release build

*BULLET
* download http://digitalknob.com/Download/Libs/bullet-2.82-r2704.zip
* extract to 3rdParty and rename to bullet
* copy /3rdParty/_patches_/bullet into bullet
* cd into 3rdParty/bullet and copy paste full command
mkdir mac; cd mac; \
cmake  -G "Xcode" \
-DBUILD_DEMOS=OFF \
-DBUILD_EXTRAS=OFF \
-DUSE_GLUT=OFF \
/Users/"username"/Desktop/digitalknob/3rdParty/bullet; \
xcodebuild -configuration Debug build; \
xcodebuild -configuration Release build

*OSGBULLET
* download http://digitalknob.com/Download/Libs/osgbullet-master.zip
* extract to 3rdParty and rename to osgBullet
* copy /3rdParty/_patches_/osgBullet into osgBullet
* cd into 3rdParty/osgBullet and copy paste full command
mkdir mac; cd mac; \
cmake  -G "Xcode" \
-DOSGInstallType="Source And Build Tree" \
-DOSGBuildRoot="/Users/"username"/Desktop/digitalknob/3rdParty/OpenSceneGraph/mac" \
-DOSGSourceRoot="/Users/"username"/Desktop/digitalknob/3rdParty/OpenSceneGraph" \
-DBulletInstallType="Source And Build Tree" \
-DBulletBuildRoot="/Users/"username"/Desktop/digitalknob/3rdParty/bullet/mac" \
-DBulletSourceRoot="/Users/"username"/Desktop/digitalknob/3rdParty/bullet" \
-DosgWorks_DIR="/Users/"username"/Desktop/digitalknob/3rdParty/osgWorks/mac/lib" \
-DBUILD_SHARED_LIBS=OFF \
-DOSGBULLET_BUILD_APPLICATIONS=OFF \
-DOSGBULLET_BUILD_EXAMPLES=OFF \
-DOSGBULLET_INSTALL_DATA=OFF \
/Users/"username"/Desktop/digitalknob/3rdParty/osgBullet; \
xcodebuild -configuration Debug build; \
xcodebuild -configuration Release build

*THREADPOOL
* download http://digitalknob.com/Download/Libs/threadpool-0_2_5-src.zip
* extract to 3rdParty and rename to threadpool
* copy /3rdParty/_patches_/threadpool into threadpool

*DUKTAPE
* download http://digitalknob.com/Download/Libs/duktape-1.2.2.tar
* extract to 3rdParty and rename to duktape
* copy /3rdParty/_patches_/duktape into duktape

*CEF
* TODO

*DIGITALKNOB
* cd into /DKPlugins and copy paste full command
mkdir mac; cd mac; \
cmake  -G "Xcode" \
-DMAC=ON \
/Users/"username"/Desktop/digitalknob/DKPlugins; \
xcodebuild -configuration Debug build; \
xcodebuild -configuration Release build

*DKApp
* cd into Apps/DKApp and copy paste full command
mkdir mac; cd mac; \
cmake  -G "Xcode" \
-DMAC=ON \
/Users/"username"/Desktop/digitalknob/DKApps/DKApp; \
xcodebuild -configuration Debug build; \
xcodebuild -configuration Release build