# Install Prerequisites

Using MacPorts (or HomeBrew, but these instructions will assume MacPorts), install the required libraries.

    sudo port install boost db48 openssl miniupnpc qrencode qt4-mac

**Important**: The makefile and QT project file assume a build for a 32-bit target for maximum compatibility. Edit /opt/local/etc/macports/macports.conf and uncomment "build_arch i386". It is possible to have a second 32-bit install just for these builds.

**Also Important**: The current version of boost (1.53 at time of writing) does not work with i386 builds. You will need to install 1.47.0 from MacPorts svn (svn co --revision 85591 http://svn.macports.org/repository/macports/trunk/dports/devel/boost). See https://trac.macports.org/wiki/howto/InstallingOlderPort for details.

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