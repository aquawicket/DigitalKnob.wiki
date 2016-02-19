DKApp should compile on Mac. Testing and development for OSX/iOS are a little behind. my mac crashed :(

Here are the step by step instruction and commands to get each tool for the toolchain and compiling of each libraries. The libraries necessary for DKApp are working, but untested. 


MAC OSX install
---------------

OSX 10.10.1 (Yosemity) 

**MACPORTS**
* install MacPorts https://www.macports.org/install.php

**SUBVERSION**
* sudo port install subversion
* cd Desktop
* svn checkout https://github.com/aquawicket/DigitalKnob/trunk/ digitalknob

**XCODE**
* https://developer.apple.com/downloads/
* install XCode 6.1
* run XCode to finish setting up environment 

**CMAKE**
* install CMake http://DigitalKnob.com/Download/Tools/cmake-3.4.0-rc1-Darwin-x86_64.dmg
* sudo port install cmake


**Single commands to build all libraries**

(In Terminal)
cd into /digitalknob/DKPlugins (each library command assumes you are here)
In order, copy and paste each command.

FATAL: all occurences of /"username"/ must be replaced with your correct directory name. 
      It's best to just copy this document and do a "replace all" ;)

	  

**BOOST** (paste these individually)

cd 3rdParty; curl -O http://digitalknob.com/Download/Libs/boost_1_57_0.zip; unzip -a -o boost_1_57_0.zip; mv boost_1_57_0 boost; cp -RfXv "_patches/boost" "."; cd boost; sudo ./bootstrap.sh

sudo ./bjam --toolset=darwin address-model=64 link=static variant=debug runtime-debugging=on runtime-link=static --threading=multi --with-thread --with-chrono --with-date_time --with-regex --with-filesystem --stagedir=/Users/"username"/Desktop/digitalknob/DKPlugins/3rdParty/boost/mac/Debug

sudo ./bjam --toolset=darwin address-model=64 link=static variant=release runtime-debugging=off runtime-link=static --threading=multi --with-thread --with-chrono --with-date_time --with-regex --with-filesystem --stagedir=/Users/"username"/Desktop/digitalknob/DKPlugins/3rdParty/boost/mac/Release; cd ../../


**ZLIB**

cd 3rdParty; curl -O http://digitalknob.com/Download/Libs/zlib128.zip; unzip -a -o zlib128.zip; mv zlib-1.2.8 zlib; cp -RfXv "_patches/zlib" "."; cd zlib; mkdir mac; cd mac; cmake -G "Xcode" ../../zlib -DCMAKE_OSX_ARCHITECTURES="x86_64"; xcodebuild -target zlibstatic -configuration Debug build; xcodebuild -target zlibstatic -configuration Release build; cd ../../../


**THREADPOOL**

cd 3rdParty; curl -O http://digitalknob.com/Download/Libs/threadpool-0_2_5-src.zip; unzip -a -o threadpool-0_2_5-src.zip; mv threadpool-0_2_5-src threadpool; cd ../


**DUKTAPE**

cd 3rdParty; curl -O http://digitalknob.com/Download/Libs/duktape-1.2.2.tar; tar xopf duktape-1.2.2.tar; mv duktape-1.2.2 duktape; cp -RfXv "_patches/duktape" "."; cd ../


**FREETYPE**

cd 3rdParty; curl -O http://digitalknob.com/Download/Libs/freetype-2.5.5.tar.gz; gunzip -c freetype-2.5.5.tar.gz | tar xopf -; mv freetype-2.5.5 freetype; cp -RfXv "_patches/freetype" "."; cd freetype; mkdir mac; cd mac; cmake -G "Xcode" ../../freetype -DCMAKE_OSX_ARCHITECTURES="x86_64"; xcodebuild -target freetype -configuration Debug build; xcodebuild -target freetype -configuration Release build; cd ../../../


**BZIP2**

cd 3rdParty; curl -O http://digitalknob.com/Download/Libs/bzip2-1.0.6.tar.gz; gunzip -c bzip2-1.0.6.tar.gz | tar xopf -; mv bzip2-1.0.6 bzip2; cp -RfXv "_patches/bzip2" "."; cp -RfXv "bzip2" "bzip3"; mv bzip3 bzip2/mac; cd bzip2; cd mac; make CXXFLAGS="-arch x86_64" CFLAGS="-arch x86_64" LDFLAGS="-arch x86_64"; cd ../../../


**XZ**

cd 3rdParty; curl -O http://digitalknob.com/Download/Libs/xz-5.2.0.tar.gz; gunzip -c xz-5.2.0.tar.gz | tar xopf -; mv xz-5.2.0 xz; cd xz; mkdir mac; cd mac; mkdir Debug; cd Debug; ../../configure --disable-shared --enable-static; make CXXFLAGS="-arch x86_64" CFLAGS="-arch x86_64" LDFLAGS="-arch x86_64"; cd ../; mkdir Release; cd Release; ../../configure --disable-shared --enable-static; make CXXFLAGS="-arch x86_64" CFLAGS="-arch x86_64" LDFLAGS="-arch x86_64"; cd ../../../../


**ARCHIVE**

cd 3rdParty; curl -O http://digitalknob.com/Download/Libs/libarchive-2.8.5.zip; unzip -a -o libarchive-2.8.5.zip; mv libarchive-2.8.5 archive; cp -RfXv "_patches/archive" "."; cd archive; mkdir mac; cd mac; cmake -G "Xcode" ../../archive -DCMAKE_OSX_ARCHITECTURES="x86_64" -DCMAKE_C_FLAGS="-I/Users/"username"/Desktop/digitalknob/DKPlugins/3rdParty/zlib/mac" -DBUILD_TESTING=OFF -DENABLE_TEST=OFF -DENABLE_ACL=OFF -DENABLE_CPIO=OFF -DENABLE_CNG=OFF -DENABLE_ICONV=OFF -DENABLE_NETTLE=OFF -DENABLE_OPENSSL=OFF -DENABLE_TAR=ON -DENABLE_XATTR=OFF -DLIBXML2_INCLUDE_DIR="" -DLIBXML2_LIBRARIES="" -DLIBXML2_XMLLINT_EXECUTABLE="" -DLZO2_INCLUDE_DIR="" -DLZO2_LIBRARY="" -DEXPAT_INCLUDE_DIR="" -DEXPAT_LIBRARY="" -DICONV_INCLUDE_DIR="" -DZLIB_INCLUDE_DIR=/Users/"username"/Desktop/digitalknob/DKPlugins/3rdParty/zlib -DZLIB_LIBRARY=/Users/"username"/Desktop/digitalknob/DKPlugins/3rdParty/zlib/mac/Release/libz.a -DLZMA_INCLUDE_DIR=/Users/"username"/Desktop/digitalknob/DKPlugins/3rdParty/xz/src/liblzma/api -DLZMA_LIBRARY=/Users/"username"/Desktop/digitalknob/DKPlugins/3rdParty/xz/mac/Release/src/liblzma/.libs/liblzma.a -DBZIP2_INCLUDE_DIR=/Users/"username"/Desktop/digitalknob/DKPlugins/3rdParty/bzip2 -DBZIP2_LIBRARY_DEBUG=/Users/"username"/Desktop/digitalknob/DKPlugins/3rdParty/bzip2/mac/libbz2.a -DBZIP2_LIBRARY_RELEASE=/Users/"username"/Desktop/digitalknob/DKPlugins/3rdParty/bzip2/mac/libbz2.a; xcodebuild -target archive_static -configuration Debug build; xcodebuild -target archive_static -configuration Release build; cd ../../../


**GIF**

cd 3rdParty; curl -O http://digitalknob.com/Download/Libs/giflib-5.1.1.tar.gz; gunzip -c giflib-5.1.1.tar.gz | tar xopf -; mv giflib-5.1.1 gif; cp -RfXv "_patches/gif" "."; cd gif; mkdir mac; cd mac; mkdir Debug; cd Debug; ../../configure --disable-shared --enable-static; make CXXFLAGS="-arch x86_64" CFLAGS="-arch x86_64" LDFLAGS="-arch x86_64"; cd ../; mkdir Release; cd Release; ../../configure --disable-shared --enable-static; make CXXFLAGS="-arch x86_64" CFLAGS="-arch x86_64" LDFLAGS="-arch x86_64"; cd ../../../../


**JPEG**

cd 3rdParty; curl -O http://digitalknob.com/Download/Libs/jpegsr6b.zip; unzip -a -o jpegsr6b.zip; mv jpeg-6b jpeg; cp -RfXv "_patches/jpeg" "."; cd jpeg; mkdir mac; cd mac; cmake -G "Xcode" ../../jpeg -DCMAKE_OSX_ARCHITECTURES="x86_64"; xcodebuild -target jpeg-static -configuration Debug build; xcodebuild -target jpeg-static -configuration Release build; cd ../../../


**TIFF**

cd 3rdParty; curl -O http://digitalknob.com/Download/Libs/tiff-4.0.3.zip; unzip -a -o tiff-4.0.3.zip; mv tiff-4.0.3 tiff; cp -RfXv "_patches/tiff" "."; cd tiff; mkdir mac; cd mac; cmake -G "Xcode" ../../tiff -DCMAKE_OSX_ARCHITECTURES="x86_64"; xcodebuild -target tiff-static -configuration Debug build; xcodebuild -target tiff-static -configuration Release build; cd ../../../


**PNG**

cd 3rdParty; curl -O http://digitalknob.com/Download/Libs/libpng-1.7.0beta34.tar.gz; gunzip -c libpng-1.7.0beta34.tar.gz | tar xopf -; mv libpng-1.7.0beta34 png; cp -RfXv "_patches/png" "."; cd png; mkdir mac; cd mac; cmake -G "Xcode" ../../png -DCMAKE_OSX_ARCHITECTURES="x86_64"; -DCMAKE_C_FLAGS="-I/Users/"username"/Desktop/digitalknob/DKPlugins/3rdParty/zlib/mac" -DPNG_SHARED=OFF -DPNG_TESTS=OFF -DZLIB_INCLUDE_DIR=/Users/"username"/Desktop/digitalknob/DKPlugins/3rdParty/zlib -DZLIB_LIBRARY=/Users/"username"/Desktop/digitalknob/DKPlugins/3rdParty/zlib/mac/Release/libz.a ; xcodebuild -target png17_static -configuration Debug build; xcodebuild -target png17_static -configuration Release build; cd ../../../


**OPENSSL**

* TODO


**CURL**

cd 3rdParty; curl -O http://digitalknob.com/Download/Libs/curl-7.34.0.zip; unzip -a -o curl-7.34.0.zip; mv curl-7.34.0 curl; cp -RfXv "_patches/curl" "."; cd curl; mkdir mac; cd mac; cmake -G "Xcode" ../../curl -DCMAKE_OSX_ARCHITECTURES="x86_64" -DCMAKE_C_FLAGS="-I/Users/"username"/Desktop/digitalknob/DKPlugins/3rdParty/zlib/mac" -DBUILD_CURL_EXE=OFF -DBUILD_CURL_TESTS=OFF -DCMAKE_USE_OPENSSL=OFF -DCURL_STATICLIB=ON -DCURL_DISABLE_LDAP=ON -DZLIB_INCLUDE_DIR=/Users/"username"/Desktop/digitalknob/DKPlugins/3rdParty/zlib -DZLIB_LIBRARY=/Users/"username"/Desktop/digitalknob/DKPlugins/3rdParty/zlib/mac/Release/libz.a; xcodebuild -target libcurl -configuration Debug build; xcodebuild -target libcurl -configuration Release build; cd ../../../


**PUGIXML**

cd 3rdParty; curl -O http://digitalknob.com/Download/Libs/pugixml-1.6.zip; unzip -a -o pugixml-1.6.zip; mv pugixml-1.6 pugixml; cd ../


**ROCKET**

cd 3rdParty; curl -O http://digitalknob.com/Download/Libs/libRocket-master.zip; unzip -a -o libRocket-master.zip; mv libRocket-master rocket; cp -RfXv "_patches/rocket" "."; cd rocket; mkdir mac; cd mac; cmake -G "Xcode" ../../rocket -DCMAKE_OSX_ARCHITECTURES="x86_64" -DBUILD_SHARED_LIBS=OFF -DFREETYPE_INCLUDE_DIR_freetype2=/Users/"username"/Desktop/digitalknob/DKPlugins/3rdParty/freetype/include -DFREETYPE_INCLUDE_DIR_ft2build=/Users/"username"/Desktop/digitalknob/DKPlugins/3rdParty/freetype/include -DFREETYPE_LIBRARY=/Users/"username"/Desktop/digitalknob/DKPlugins/3rdParty/freetype/mac/Release/libfreetype.a; xcodebuild -configuration Debug build; xcodebuild -configuration Release build; cd ../../../


**CEF**

* TODO


**OPENAL**

cd 3rdParty; curl -O http://digitalknob.com/Download/Libs/openal-1.15.1.zip; unzip -a -o openal-1.15.1.zip; mv openal-1.15.1 openal; cp -RfXv "_patches/openal" "."; cd openal; mkdir mac; cd mac; cmake -G "Xcode" ../../openal -DCMAKE_OSX_ARCHITECTURES="x86_64" -DLIBTYPE=STATIC -DEXAMPLES=OFF -DFORCE_STATIC_VCRT=ON; xcodebuild -target openal -configuration Debug build; xcodebuild -target openal -configuration Release build; cd ../../../


**FREEALUT**

cd 3rdParty; curl -O http://digitalknob.com/Download/Libs/freealut-1.1.0-src.zip; unzip -a -o freealut-1.1.0-src.zip; mv freealut-1.1.0-src freealut; cp -RfXv "_patches/freealut" "."; cd freealut; mkdir mac; cd mac; cmake -G "Xcode" ../../freealut -DCMAKE_OSX_ARCHITECTURES="x86_64" -DOPENAL_INCLUDE_DIR=/Users/"username"/Desktop/digitalknob/DKPlugins/3rdParty/openal/include -DOPENAL_LIB_DIR=/Users/"username"/Desktop/digitalknob/DKPlugins/3rdParty/openal/mac; xcodebuild -configuration Debug build; xcodebuild -configuration Release build; cd ../../../


**OGG**

cd 3rdParty; curl -O http://digitalknob.com/Download/Libs/libogg-1.3.2.zip; unzip -a -o libogg-1.3.2.zip; mv libogg-1.3.2 ogg; cp -RfXv "_patches/ogg" "."; cd ogg; mkdir mac; cd mac; mkdir Debug; cd Debug; ../../configure --disable-shared --enable-static --build=x86_64; make CXXFLAGS="-arch x86_64" CFLAGS="-arch x86_64" LDFLAGS="-arch x86_64"; cd ../; mkdir Release; cd Release; ../../configure --disable-shared --enable-static --build=x86_64; make CXXFLAGS="-arch x86_64" CFLAGS="-arch x86_64" LDFLAGS="-arch x86_64"; sudo make install; cd ../../../../


**VORBIS**

cd 3rdParty; curl -O http://digitalknob.com/Download/Libs/libvorbis-1.3.5.zip; unzip -a -o libvorbis-1.3.5.zip; mv libvorbis-1.3.5 vorbis; cp -RfXv "_patches/vorbis" "."; cd vorbis; mkdir mac; cd mac; mkdir Debug; cd Debug; ../../configure --disable-shared --enable-static --build=x86_64 --with-ogg-libraries=/Users/"username"/Desktop/digitalknob/DKPlugins/3rdParty/ogg/mac/Debug/src/.libs --with-ogg-includes=/Users/"username"/Desktop/digitalknob/DKPlugins/3rdParty/ogg/include; make CXXFLAGS="-arch x86_64" CFLAGS="-arch x86_64" LDFLAGS="-arch x86_64"; cd ../; mkdir Release; cd Release; ../../configure --disable-shared --enable-static --build=x86_64 --with-ogg-libraries=/Users/"username"/Desktop/digitalknob/DKPlugins/3rdParty/ogg/mac/Release/src/.libs --with-ogg-includes=/Users/"username"/Desktop/digitalknob/DKPlugins/3rdParty/ogg/include; make CXXFLAGS="-arch x86_64" CFLAGS="-arch x86_64" LDFLAGS="-arch x86_64"; cd ../../../../


**RTMIDI**

cd 3rdParty; curl -O http://digitalknob.com/Download/Libs/rtmidi-2.1.0.tar.gz; gunzip -c rtmidi-2.1.0.tar.gz | tar xopf -; mv rtmidi-2.1.0 rtmidi; cp -RfXv "_patches/rtmidi" "."; cd rtmidi; mkdir mac; cd mac; cmake -G "Xcode" -DCMAKE_OSX_ARCHITECTURES="x86_64" ../../rtmidi ; xcodebuild -target RtMidi -configuration Debug build; xcodebuild -target RtMidi -configuration Release build; cd ../../../


**BULLET**

cd 3rdParty; curl -O http://digitalknob.com/Download/Libs/bullet-2.82-r2704.zip; unzip -a -o bullet-2.82-r2704.zip; mv bullet-2.82-r2704 bullet; cp -RfXv "_patches/bullet" "."; cd bullet; mkdir mac; cd mac; cmake -G "Xcode" ../../bullet -DCMAKE_OSX_ARCHITECTURES="x86_64" -DBUILD_DEMOS=OFF -DBUILD_EXTRAS=OFF -DUSE_GLUT=OFF; xcodebuild -configuration Debug build; xcodebuild -configuration Release build; cd ../../../


**OSG**

cd 3rdParty; curl -O http://digitalknob.com/Download/Libs/OpenSceneGraph-3.4.0.zip; unzip -a -o OpenSceneGraph-3.4.0.zip; mv OpenSceneGraph-3.4.0 OpenSceneGraph; cp -RfXv "_patches/OpenSceneGraph" "."; cd OpenSceneGraph; mkdir mac; cd mac; cmake -G "Xcode" ../../OpenSceneGraph -DCMAKE_CXX_FLAGS="-I/Users/"username"/Desktop/digitalknob/DKPlugins/3rdParty/zlib/mac -I/Users/"username"/Desktop/digitalknob/DKPlugins/3rdParty/png/mac -I/Users/"username"/Desktop/digitalknob/DKPlugins/3rdParty/tiff/mac -I/Users/"username"/Desktop/digitalknob/DKPlugins/3rdParty/jpeg/mac" -DCMAKE_OSX_ARCHITECTURES="x86_64" -DOSG_CXX_LANGUAGE_STANDARD="C++98" -DBUILD_OSG_APPLICATIONS=OFF -DDYNAMIC_OPENTHREADS=OFF -DDYNAMIC_OPENSCENEGRAPH=OFF -DOSG_GL_DISPLAYLISTS_AVAILABLE=OFF -DOSG_GL_MATRICES_AVAILABLE=ON -DOSG_GL_VERTEX_FUNCS_AVAILABLE=ON -DOSG_GL_VERTEX_ARRAY_FUNCS_AVAILABLE=ON -DOSG_GL_FIXED_FUNCTION_AVAILABLE=ON -DOSG_CPP_EXCEPTIONS_AVAILABLE=ON -DOSG_GL1_AVAILABLE=ON -DOSG_GL2_AVAILABLE=ON -DOSG_GL3_AVAILABLE=OFF -DOSG_GLES1_AVAILABLE=OFF -DOSG_GLES2_AVAILABLE=OFF -DOSG_GL_LIBRARY_STATIC=OFF -DOSG_MSVC_VERSIONED_DLL=OFF -DOSG_USE_QT=OFF -DCURL_INCLUDE_DIR=/Users/"username"/Desktop/digitalknob/DKPlugins/3rdParty/curl/include -DCURL_LIBRARY=/Users/"username"/Desktop/digitalknob/DKPlugins/3rdParty/curl/mac/lib/Release/libcurl.a -DFREETYPE_INCLUDE_DIR_freetype2=/Users/"username"/Desktop/digitalknob/DKPlugins/3rdParty/freetype/include -DFREETYPE_INCLUDE_DIR_ft2build=/Users/"username"/Desktop/digitalknob/DKPlugins/3rdParty/freetype/include -DFREETYPE_LIBRARY=/Users/"username"/Desktop/digitalknob/DKPlugins/3rdParty/freetype/mac/Release/libfreetype.a -DJPEG_INCLUDE_DIR=/Users/"username"/Desktop/digitalknob/DKPlugins/3rdParty/jpeg -DJPEG_LIBRARY=/Users/"username"/Desktop/digitalknob/DKPlugins/3rdParty/jpeg/mac/Release/libjpeg-static.a -DTIFF_INCLUDE_DIR=/Users/"username"/Desktop/digitalknob/DKPlugins/3rdParty/tiff/libtiff -DTIFF_LIBRARY=/Users/"username"/Desktop/digitalknob/DKPlugins/3rdParty/tiff/mac/Release/libtiff-static.a -DZLIB_INCLUDE_DIR=/Users/"username"/Desktop/digitalknob/DKPlugins/3rdParty/zlib -DZLIB_LIBRARY=/Users/"username"/Desktop/digitalknob/DKPlugins/3rdParty/zlib/mac/Release/libz.a -DPNG_LIBRARY=/Users/"username"/Desktop/digitalknob/DKPlugins/3rdParty/png/mac/Release/libpng17.a -DPNG_LIBRARY_DEBUG=/Users/"username"/Desktop/digitalknob/DKPlugins/3rdParty/png/mac/Debug/libpng17d.a -DPNG_PNG_INCLUDE_DIR=/Users/"username"/Desktop/digitalknob/DKPlugins/3rdParty/png -DGIFLIB_INCLUDE_DIR=/Users/"username"/Desktop/digitalknob/DKPlugins/3rdParty/gif/lib -DGIFLIB_LIBRARY=/Users/"username"/Desktop/digitalknob/DKPlugins/3rdParty/gif/mac/Release/lib/.libs/libgif.a -DBoost_INCLUDE_DIR=""; xcodebuild -configuration Debug build; xcodebuild -configuration Release build; cd ../../../


**OSGWORKS**

cd 3rdParty; curl -O http://digitalknob.com/Download/Libs/osgworks-master.zip; unzip -a -o osgworks-master.zip; mv osgworks-master osgWorks; cp -RfXv "_patches/osgWorks" "."; cd osgWorks; mkdir mac; cd mac; cmake -G "Xcode" ../../osgWorks -DCMAKE_OSX_ARCHITECTURES="x86_64" -DOSGInstallType="Source And Build Tree" -DOSGBuildRoot="/Users/"username"/Desktop/digitalknob/DKPlugins/3rdParty/OpenSceneGraph/mac" -DOSGSourceRoot="/Users/"username"/Desktop/digitalknob/DKPlugins/3rdParty/OpenSceneGraph" -DBUILD_SHARED_LIBS=OFF -DOSGWORKS_BUILD_APPS=OFF -DOSGWORKS_INSTALL_DATA=OFF -DDIRECTINPUT_ARCH_x64=OFF -DBoost_INCLUDE_DIR=""; xcodebuild -configuration Debug build; xcodebuild -configuration Release build; cd ../../../


**OSGAUDIO**

cd 3rdParty; curl -O http://digitalknob.com/Download/Libs/osgaudio-master.zip; unzip -a -o osgaudio-master.zip; mv osgaudio-master osgAudio; cp -RfXv "_patches/osgAudio" "."; cd osgAudio; mkdir mac; cd mac; cmake  -G "Xcode" ../../osgAudio -DCMAKE_OSX_ARCHITECTURES="x86_64" -DCMAKE_CXX_FLAGS="-I/Users/"username"/Desktop/digitalknob/DKPlugins/3rdParty/openal/include -I/Users/"username"/Desktop/digitalknob/DKPlugins/3rdParty/freealut/include" -DOSGInstallType="Source And Build Tree" -DOSGBuildRoot=/Users/"username"/Desktop/digitalknob/DKPlugins/3rdParty/OpenSceneGraph/mac -DOSGSourceRoot=/Users/"username"/Desktop/digitalknob/DKPlugins/3rdParty/OpenSceneGraph -DALUT_INCLUDE_DIR=/Users/"username"/Desktop/digitalknob/DKPlugins/3rdParty/freealut/include -DALUT_LIBRARY=/Users/"username"/Desktop/digitalknob/DKPlugins/3rdParty/freealut/mac/Release/libalut_static.a -DALUT_LIBRARY_DEBUG=/Users/"username"/Desktop/digitalknob/DKPlugins/3rdParty/freealut/mac/Debug/libalut_static.a -D0_BUILD_EXAMPLES_OALPP=OFF -D0_BUILD_EXAMPLES_OSGAUDIO=OFF -D0_BUILD_EXAMPLES_OSGAUDIO_LOWLEVEL=OFF -D0_ENABLE_SUBSYSTEM_OPENAL=ON -D0_ENABLE_SUBSYSTEM_FMOD=OFF -DFMOD_INCLUDE_DIR="" -DFMOD_LIBRARY="" -DOSGAUDIO_INSTALL_DATA=OFF -DOPENAL_INCLUDE_DIR=/Users/"username"/Desktop/digitalknob/DKPlugins/3rdParty/openal/include/AL -DOPENAL_LIBRARY=/Users/"username"/Desktop/digitalknob/DKPlugins/3rdParty/openal/mac/Release/libopenal.a -DOGG_INCLUDE_DIR=/Users/"username"/Desktop/digitalknob/DKPlugins/3rdParty/ogg/include -DOGG_LIBRARY=/Users/"username"/Desktop/digitalknob/DKPlugins/3rdParty/ogg/mac/Release/src/.libs/libogg.a -DOGG_LIBRARY_DEBUG=/Users/"username"/Desktop/digitalknob/DKPlugins/3rdParty/ogg/mac/Debug/src/.libs/libogg.a -DVORBIS_INCLUDE_DIR=/Users/"username"/Desktop/digitalknob/DKPlugins/3rdParty/vorbis/include -DVORBIS_LIBRARY=/Users/"username"/Desktop/digitalknob/DKPlugins/3rdParty/vorbis/mac/Release/lib/.libs/libvorbis.a -DVORBIS_LIBRARY_DEBUG=/Users/"username"/Desktop/digitalknob/DKPlugins/3rdParty/vorbis/mac/Debug/lib/.libs/libvorbis.a -DVORBISFILE_INCLUDE_DIR=/Users/"username"/Desktop/digitalknob/DKPlugins/3rdParty/vorbis/include -DVORBISFILE_LIBRARY=/Users/"username"/Desktop/digitalknob/DKPlugins/3rdParty/vorbis/mac/Release/lib/.libs/libvorbisfile.a -DVORBISFILE_LIBRARY_DEBUG=/Users/"username"/Desktop/digitalknob/DKPlugins/3rdParty/vorbis/mac/Debug/lib/.libs/libvorbisfile.a /Users/"username"/Desktop/digitalknob/DKPlugins/3rdParty/osgAudio; xcodebuild -configuration Debug build; xcodebuild -configuration Release build; cd ../../../


**OSGBULLET**

cd 3rdParty; curl -O http://digitalknob.com/Download/Libs/osgbullet-master.zip; unzip -a -o osgbullet-master.zip; mv osgbullet-master osgBullet; cp -RfXv "_patches/osgBullet" "."; cd osgBullet; mkdir mac; cd mac; cmake -G "Xcode" ../../osgBullet -DCMAKE_OSX_ARCHITECTURES="x86_64" -DOSGInstallType="Source And Build Tree" -DOSGBuildRoot="/Users/"username"/Desktop/digitalknob/DKPlugins/3rdParty/OpenSceneGraph/mac" -DOSGSourceRoot="/Users/"username"/Desktop/digitalknob/DKPlugins/3rdParty/OpenSceneGraph" -DBulletInstallType="Source And Build Tree" -DBulletBuildRoot="/Users/"username"/Desktop/digitalknob/DKPlugins/3rdParty/bullet/mac" -DBulletSourceRoot="/Users/"username"/Desktop/digitalknob/DKPlugins/3rdParty/bullet" -DosgWorks_DIR="/Users/"username"/Desktop/digitalknob/DKPlugins/3rdParty/osgWorks/mac/lib" -DBUILD_SHARED_LIBS=OFF -DOSGBULLET_BUILD_APPLICATIONS=OFF -DOSGBULLET_BUILD_EXAMPLES=OFF -DOSGBULLET_INSTALL_DATA=OFF; xcodebuild -configuration Debug build; xcodebuild -configuration Release build; cd ../../../


**DIGITALKNOB**

mkdir mac; cd mac; cmake -G "Xcode" ../../DKPlugins -DCMAKE_OSX_ARCHITECTURES="x86_64" -DMAC=ON; xcodebuild -configuration Debug build; xcodebuild -configuration Release build; cd ../../../


**DKTest1**

cd ..; cd DKApps; cd DKTest1; mkdir mac; cd mac; cmake -G "Xcode" ../../DKTest1 -DCMAKE_OSX_ARCHITECTURES="x86_64" -DMAC=ON; xcodebuild -configuration Debug build; xcodebuild -configuration Release build; cd ../../../DKPlugins