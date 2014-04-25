**DRAFT -- TESTING HAS NOT BEEN COMPLETED ON THIS SECTION!**

In testing, OS X 10.9.x "Mavericks," could be used to build the daemon, but problems were encountered while building the QT client.

# Install XCode
(tested under 4.6.2)

1. Once installed, active the Xcode Command Line Tools extension
1. Install the Mac OS X 10.6 Core Library

# Environment Setup
1. [with MacPorts](#MacPorts)
1. with Homebrew
1. Manually

## MacPorts 

Install the MacPorts package manager, if you haven't already. If you have, you may need to update the installed libraries to match the required compilation flags. All dependencies should be compiled with these flags:

```
-mmacosx-version-min=10.6 -arch x86_64 -isysroot $(xcode-select --print-path)/Platforms/MacOSX.platform/Developer/SDKs/MacOSX10.6.sdk
```

### Configure MacPorts to compile dependencies with the correct flags
The makefile and QT project file assume a build for a 32-bit target for maximum compatibility, so you will need to edit _/opt/local/etc/macports/macports.conf_ to include the `macosx_deployment_target` flag:

```
# Building for lowest-common denominator OSX 10.6, 64-bit
macosx_deployment_target 10.6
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
sudo port install db48@+no_java openssl miniupnpc qrencode boost
```
This may take a while, and, depending on how your system is set up, you may be prompted to install an update to Java (which, presumably is for one of the dependencies other than Berkeley-DB 4.8).

### Install QT 4.8 framework libraries for OS X

TBA - Link to download and then installation instructions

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