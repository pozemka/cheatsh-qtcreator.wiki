**On Windows** to work with secure connections (HTTPS) Qt Creator and therefore Cheat.sh plug-in require OpenSSL libraries.

If you installed Qt Creator with installer provided by Qt it should already have said libraries. Exception is 4.9.x version of Qt Creator (see [#12](https://github.com/pozemka/cheatsh-qtcreator/issues/12)).

If you **built Qt Creator** yourself or have **installed 4.9.x** version please [download OpenSSL installer](https://slproweb.com/products/Win32OpenSSL.html). You can choose to copy OpenSSl DLLs to the Windows system directory _or_ to add them to the PATH environment variable _or_ to copy them to Qt Creator `bin/` directory. You need `libssl-1_1` and `libcrypto-1_1` dlls.

Without OpenSSL libraries only insecure (HTTP) connections will be available. This means that you should change server URL in settings to use insecure protocol (`http://cheat.sh`). Update check will be unavailable.

* See [INSTALL](https://github.com/pozemka/cheatsh-qtcreator/blob/master/INSTALL.md)
* See https://doc.qt.io/QT-5/windows-requirements.html#ssl