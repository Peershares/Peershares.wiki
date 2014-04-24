Tested and confirmed to work under OS X 10.8.5 "Mountain Lion". 

In testing, OS X 10.9.x "Mavericks," could be used to build the daemon, but problems were encountered while building the QT client.

# Install XCode
(tested under 4.6.2)

1. Once installed, active the Xcode Command Line Tools extension
1. Install the Mac OS X 10.6 Core Library

# Environment Setup
1. [[with MacPorts | MacPorts]]
1. with Homebrew
1. Manually

## MacPorts 

Install the MacPorts package manager, if you haven't already. If you have, you may need to update the installed libraries to match the required compilation flags. All dependencies should be compiled with these flags:

```
-mmacosx-version-min=10.6 -arch i386 -isysroot $(xcode-select --print-path)/Platforms/MacOSX.platform/Developer/SDKs/MacOSX10.6.sdk
```

### Configure MacPorts to compile dependencies with the correct flags
The makefile and QT project file assume a build for a 32-bit target for maximum compatibility, so you will need to edit _/opt/local/etc/macports/macports.conf_ to include the `macosx_deployment_target` and uncomment the `build_arch` setting:

```
# Building for lowest-common denominator OSX 10.6, 32-bit
# (see build_arch i386 later in this file)
macosx_deployment_target 10.6

# CPU architecture to compile for. Defaults to i386 or ppc on Mac OS X 10.5
# and earlier, depending on the CPU type detected at runtime. On Mac OS X 10.6
# the default is x86_64 if the CPU supports it, i386 otherwise.
# PEERSHARES: overrode to default to 32-bit i386 build
build_arch                      i386
```


> **Note**: If you had already installed dependencies, prior to updating the build flags, you'll need to clear out your current installed ports and then compile them. Following this step will clear out ALL existing MacPorts ports, so use with caution. You may be better suited individually targeting the dependencies used to build Peershares, if you have specific environmental settings for other development work.
> ```
> port list installed | cut -f 1 -d' ' | uniq > /tmp/portsinstalled
> sudo port uninstall installed
> sudo port install $(cat /tmp/portsinstalled)
> ```
> Once any ports have been identified and cleaned out, go ahead and recompile the dependencies with the correct flags.

### Install Dependencies
```
sudo port install db48@+no_java openssl miniupnpc qrencode wget
```
This may take a while, and, depending on how your system is set up, you may be prompted to install an update to Java (which, presumably is for one of the dependencies other than Berkeley-DB 4.8).

### Install Boost
**Important**: As of December 2012, the boost port does not obey `macosx_deployment_target`. Gavin Andresen of the Bitcoin development has created a [fixed version of the boost portfile](http://gavinandresen-bitcoin.s3.amazonaws.com/boost_macports_fix.zip). From the _README.txt_ (located inside the zip file that you'll download):

```
mkdir -p $HOME/macports/devel
cd $HOME/macports/devel
wget http://gavinandresen-bitcoin.s3.amazonaws.com/boost_macports_fix.zip
unzip boost_macports_fix.zip

cd boost
sudo port install
```
Once Boost is installed, you'll need to configure MacPorts to look in $HOME/macports, so edit _/opt/local/etc/macports/sources.conf_ and add:

```
file:///Users/... your login name .../macports
```

### Install QT 4.8 framework libraries for OS X

Problem 3: macdeployqt created an App bundle that crashed on startup.

Solution 3: When you 'port install qt4-mac', it installs a shared-library version of Qt. macdeployqt seems to work with a shared-library version of Qt... but it really doesn't. It wants the 'Framework' version. So the solution: 'port deactivate qt4-mac' then 'port install qt4-mac +framework'.
```
port install qt4-mac +framework
```

# Building ppcoind

    cd src
    make -f makefile.osx RELEASE=true

# Building PPcoin-Qt
With the prerequisite software installed, do the following:

    qmake RELEASE=1 USE_UPNP=1 USE_QRCODE=1 bitcoin-qt.pro
    make
    export QTDIR=/opt/local/share/qt4
    T=$(contrib/qt_translations.py $QTDIR/translations src/qt/locale)
    python2.7 contrib/macdeploy/macdeployqtplus  -add-qt-tr $T -dmg -fancy contrib/macdeploy/fancy.plist PPcoin-Qt.app

After this step, you should find PPcoin-Qt.dmg in your working directory.

---
References:

http://gavintech.blogspot.com/2011/11/deploying-bitcoin-qt-on-osx.html
https://github.com/bitcoin/bitcoin/blob/master/doc/build-osx.md