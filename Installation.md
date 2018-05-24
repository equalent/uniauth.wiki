## Requirements
UNIauth requires any CGI-Apache-compatible OS like Linux, Windows, OS X. It also requires GCC on Linux and OS X for source code compilation.
### Windows Installation
To install UNIauth on Windows system you have several options. The option I prefer is XAMPP for Windows. You can download it [here](https://www.apachefriends.org/ru/index.html). After installing you should:
1. Make sure that _mod-cgi_ is enabled
2. Install all UNIauth files to the Apache directory
3. Complete installation with _uniauth_setup.exe_
### Linux Installation
To install UNIauth for Linux you should:
1. Install _build-essential_ package
2. Get all source code files from tarball or zip-archive
3. Run _uniauth_setup.sh_ to compile all files (program will ask you for configuration details)
4. Move all compiled _.cgi_ files to the _/usr/lib/cgi-bin_