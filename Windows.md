## How to build a headless Windows daemon - peersharesd.exe

#### 1. Download and install version 20120426 (mingw-get-inst-20120426.exe) of [MinGW](http://sourceforge.net/projects/mingw/files/OldFiles/mingw-get-inst/mingw-get-inst-20120426/) from [http://sourceforge.net/projects/mingw/files/OldFiles/mingw-get-inst/mingw-get-inst-20120426/](http://sourceforge.net/projects/mingw/files/OldFiles/mingw-get-inst/mingw-get-inst-20120426/)

Double click the installer and click **Next** at the welcome screen

Click **Next** at Administrator Install

Keep **"Use pre-packaged repository catalogues"** selected and click **Next**

Accept the agreement and click **Next**

Use the default path of **C:\MinGW** and click **Next**

Click **Next** at "Select Start Menu Folder"

Select Components: **C Compiler, C++ Compiler, MSYS Basic System** and click **Next**

Click **Install**

Click **Finish** after it's done installing

**1.1** Add MinGW bin folder to your PATH environment variable
(C:\MinGW\bin if you used installer defaults)

From a Windows command prompt:  
```
C:\> set PATH=%PATH%;C:\MinGW\bin
```

#### 2. Download and install [Active Perl 5.16.3 x86](http://www.activestate.com/activeperl/downloads) 
(x64 version has issues with the MinGW build that we are using)

Install with all defaults

Open a MinGW shell (MSYS) – **Start>All Programs>MinGW>MinGW Shell**

Run this command: 
```
$ mingw-get install msys-perl 
```

#### 3. Download, unpack and build required dependencies. 

Create a dependencies directory on you C:\ drive ...
```
C:\> md C:\Deps
```

**3.1** Download [OpenSSL-1.0.1g](http://www.openssl.org/source/openssl-1.0.1g.tar.gz) from [http://www.openssl.org/source/openssl-1.0.1g.tar.gz](http://www.openssl.org/source/openssl-1.0.1g.tar.gz) to C:\Deps

From a MinGw shell (MSYS), unpack the source archive with tar (this will avoid symlink issues) then configure and make:
```
$ cd /c/Deps
$ tar xvfz openssl-1.0.1g.tar.gz
$ cd openssl-1.0.1g
$ ./config
$ make
``` 

**3.2** Download [Berkeley DB 4.8.30](http://download.oracle.com/berkeley-db/db-4.8.30.NC.tar.gz) from [http://download.oracle.com/berkeley-db/db-4.8.30.NC.tar.gz](http://download.oracle.com/berkeley-db/db-4.8.30.NC.tar.gz) to C:\Deps 

From a MinGW shell (MSYS) unpack the source archive, configure, edit line 113 of db.h then make:

```
$ cd /c/Deps
$ tar xvfz db-4.8.30.NC.tar.gz
$ cd db-4.8.30.NC/build_unix
$ ../dist/configure --disable-replication --enable-mingw --enable-cxx 
```

After configuring, make sure to edit your **build_unix/db.h** by replacing line 113: 
```
typedef pthread_t db_threadid_t; 
```

with:
```
typedef u_int32_t db_threadid_t;
```

Now you can make:
```
$ make
```

**3.3** Download [Boost 1.55.0](http://sourceforge.net/projects/boost/files/boost/1.55.0/) from [http://sourceforge.net/projects/boost/files/boost/1.55.0/](http://sourceforge.net/projects/boost/files/boost/1.55.0/) to C:\Deps
 
Unzip boost inside your root C:\ folder, then bootstrap and compile from a Windows command prompt:
``` 
C:\> cd C:\Deps\boost_1_55_0\
C:\> bootstrap.bat mingw
C:\> b2 --build-type=complete --with-chrono --with-filesystem --with-program_options –-with-system --with-thread toolset=gcc stage
```

(go get a cup of coffee … this takes a minute)

**3.4** Download [MiniUPNPC-1.6.20120509](http://miniupnp.free.fr/files/miniupnpc-1.6.20120509.tar.gz) from [http://miniupnp.free.fr/files/miniupnpc-1.6.20120509.tar.gz](http://miniupnp.free.fr/files/miniupnpc-1.6.20120509.tar.gz)

Untar to C:\Deps\miniupnpc-1.6.20120509 and copy all .h files to C:\miniupnpc-1.6.20120509\miniupnpc

From a Windows command prompt:
```
C:\> cd c:\Deps\miniupnpc-1.6.20120509
md miniupnpc
copy *.h miniupnpc
```

... and make
```
C:\Deps\miniupnpc-1.6.20120509\> mingw32make.bat
```
 
**3.5** Download a zip file of the latest [Peershares master](https://github.com/Peershares/Peershares) from [https://github.com/Peershares/Peershares](https://github.com/Peershares/Peershares)

Extract the files to **C:\Peershares**

Open **C:\Peershares\src\makefile.mingw** in a text editor and edit the following lines to match:
```
L66:  -I"C:\Deps\boost_1_55_0" \
L67:  -I"C:\Deps\db-4.8.30.NC\build_unix" \
L68:  -I"C:\Deps\openssl-1.0.1g\include"
L71:  -L"C:\Deps\boost_1_55_0\stage\lib" \
L72:  -L"C:\Deps\db-4.8.30.NC\build_unix" \
L73:  -L"C:\Deps\openssl-1.0.1g"
L76:  -l boost_system-mgw46-mt-s-1_55 \
L77:  -l boost_filesystem-mgw46-mt-s-1_55 \
L78:  -l boost_program_options-mgw46-mt-s-1_55 \
L79:  -l boost_thread-mgw46-mt-s-1_55 \
L91:  INCLUDEPATHS += -I"C:\Deps\miniupnpc-1.6.20120509"
L92:  LIBPATHS += -L"C:\Deps\miniupnpc-1.6.20120509"
```

#### 4. Compile the Peershares build 

From a MinGW shell (MSYS) ...
```
$ cd /c/Peershares/src
$ mingw32-make peersharesd.exe -f makefile.mingw USE_UPNP=1
```

#### Windows QT instructions to be added shortly ...