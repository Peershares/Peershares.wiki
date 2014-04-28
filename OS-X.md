**DRAFT -- TESTING HAS NOT BEEN COMPLETED ON THIS SECTION!**

In testing, OS X 10.9.x "Mavericks," could be used to build the daemon, but problems were encountered while building the QT client.

# Install XCode
(tested under 4.6.2)

1. Once installed, active the Xcode Command Line Tools extension
1. Install the Mac OS X 10.6 Core Library

# Environment Setup
1. [with MacPorts](## MacPorts)
1. [with Homebrew](## Homebrew)
1. Manually

## MacPorts 

Install the MacPorts package manager, if you haven't already.

### Configure MacPorts to compile dependencies with the correct flags

> **Note (potential optional, confirming)**: If you had already installed dependencies, prior to updating the build flags, you'll need to clear out your current installed ports and then compile them. Following this step will clear out ALL existing MacPorts ports, so use with caution. You may be better suited individually targeting the dependencies used to build Peershares, if you have specific environmental settings for other development work.
> ```
> port list installed | cut -f 1 -d' ' | uniq > /tmp/portsinstalled
> sudo port uninstall installed
> sudo port install $(cat /tmp/portsinstalled)
> ```

### Install Dependencies
```
sudo port install db48 openssl miniupnpc qrencode
```

**Important**: The current version of Boost (1.55 at time of writing) has proven troublesome (compilation errors due to changes that conflict with OS X's native compiler). To correct this, you will need to install 1.47.0 from MacPorts' SVN (svn co --revision 85591 http://svn.macports.org/repository/macports/trunk/dports/devel/boost). Ref: [Installing an older port](https://trac.macports.org/wiki/howto/InstallingOlderPort)

(NOTE: I'M RUNNING INTO AN INSTALLATION ERROR, AN UPDATE TO THESE INSTRUCTIONS IS COMING SOON -- You can install boost 1.55 if you want to just build the daemon, but you will run into problems building the QT client)

Install Subversion. This step is optional for Mac OS X 10.5 Leopard and later, which already include a Subversion client, but you may want to install it from MacPorts anyway because its version is likely newer than the one included with your operating system:

```
sudo port install subversion
```

Check out the port with Subversion:

```
svn co --revision 85591 http://svn.macports.org/repository/macports/trunk/dports/devel/boost
```

This will create a boost directory in your current location, and populates that with everything the port needs to build. Set your context on this directory, and then install, making sure to not use a port name (if you include "boost" in the `port install` command, it will pick up the reference version (1.55), rather than the one you just downloaded:

```
cd boost
sudo port install
```

## Homebrew

1. Install Homebrew, `ruby -e "$(curl -fsSL https://raw.github.com/Homebrew/homebrew/go/install)"`
1. Run `brew doctor` to confirm that the installation is set up correctly
1. Sanity check: Run `brew update` to make sure that no formulas were added, modified, or deleted within the time that you installed it, and when you're moving on to the next step.
1. Install dependencies (not including Boost), `brew install miniupnpc openssl berkeley-db4`
1. TESTING Boost build from source -- isn't working yet

> 1. Download the latest Boost from source, at http://www.boost.org/users/download/
> 1. Expand the Boost source code (depending on the archive you downloaded, this step will differ)
> 1. From the command line, navigate to the boost directory that you just expanded. In this example, I've placed it within the $HOME directory. `cd ~/boost_1_55_0` and then run the script, `./bootstrap.sh`
> 1. Finally, to finish this step, build the Boost libs with a set of special flags (as they say on the Dogecoin boards, "[Because...REASONS!](https://github.com/dogecoin/dogecoin/blob/master-1.6/doc/build-osx.md)"). `./b2 --toolset=clang cxxflags="-stdlib=libstdc++" linkflags="-stdlib=libstdc++"   variant=release link=static threading=multi runtime-link=static --build-dir=build   --build-type=minimal stage --with-program_options --with-system --with-filesystem   --with-chrono --with-thread`
> 1. From the boost_1_55_0 directory, link the static libraries to /usr/local/lib with `ln -s libs /usr/local/lib`
> 1. Ensure the Boost headers are available from /usr/local/include/boost. If they aren't, link them from the boost_1_55_0 directory with `ln -s boost /usr/local/include/boost`

1. TESTING Boost from Homebrew -- seems to be working, at least for building the daemon

> 1. brew install boost boost-build

TODO: Test Qt compilation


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