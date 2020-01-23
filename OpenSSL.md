# Windows
**On Windows** Qt Creator and its plug-ins require OpenSSL libraries to work with secure connections (HTTPS).

If you have installed Qt Creator with [installer provided by the Qt Company](https://www.qt.io/download), it should already have those libraries. Exception is 4.9.x version of Qt Creator (see [QTCREATORBUG-22853](https://bugreports.qt.io/browse/QTCREATORBUG-22853)).

If you have **built Qt Creator** yourself or have **installed 4.9.x** version, please [install OpenSSL](https://slproweb.com/products/Win32OpenSSL.html) (light installer is sufficient). You can choose to copy OpenSSl DLLs to the Windows system directory _or_ to add them to the PATH environment variable _or_ to copy them to Qt Creator `bin/` directory. You need `libssl-1_1.dll` and `libcrypto-1_1.dll`. Or you can install OpenSSL with Qt online installer ([see how](https://stackoverflow.com/a/59072649/149897)).

Without OpenSSL libraries only insecure (HTTP) connections are available. In this case you have to change URL in plug-in settings to `http://cheat.sh`. Automatic check for plug-in updates is unavailable without OpenSSL libraries.

* See [INSTALL](https://github.com/pozemka/cheatsh-qtcreator/blob/master/INSTALL.md)
* See https://doc.qt.io/QT-5/windows-requirements.html#ssl
* [QTCREATORBUG-22853](https://bugreports.qt.io/browse/QTCREATORBUG-22853)
* Bug ~~[#12](https://github.com/pozemka/cheatsh-qtcreator/issues/12)~~
* [Message](https://lists.qt-project.org/pipermail/qt-creator/2020-January/008315.html) in Qt-creator mailing list 

# Linux
No special steps are required.