## Development Requirements

- **Python 2.7**
    - Make sure you have Tkinter: `import Tkinter` should not give any errors.
- **openCV** (library required for running the server source code, currently 2.4.x, *not* 3.x)
    - [install with homebrew on OS X](https://jjyap.wordpress.com/2014/05/24/installing-opencv-2-4-9-on-mac-osx-with-python-support/). OS X/MacOS now require the extra step of editing your .bash_profile to include the line `export PYTHONPATH=$PYTHONPATH:/usr/local/lib/python2.7/site-packages`. You may have to `touch ~/.bash_profile` to create the file before editing it.
    - [install on Windows](http://docs.opencv.org/2.4/doc/tutorials/introduction/windows_install/windows_install.html) -- openCV requires the numpy library as well, which requires extra installation
    - alternatively, you can use Anaconda and install the [opencv package](https://anaconda.org/menpo/opencv)
- **PyInstaller** (library required for exporting the server to an executable app, currently 3.1)
    - this can be installed with [pip](https://pip.pypa.io/en/stable/): `pip install pyinstaller`

## Development
The server source files live in server/src. It can be run as `python server.py`. If you get import errors, refer to the above development requirements on what you might be missing.

If you're working on server development, you should look over the [iHart server page](https://github.com/ihart-mhc/ihart/wiki/iHart-Server) on this wiki.

Exporting new versions of the server with PyInstaller uses the `cvServer.spec` file; if PyInstaller was installed via pip, you can use `pyinstaller cvServer.spec` (from the server/src folder) to export a new version.

When new versions have been exported, come to GitHub and tag new releases so that they can be downloaded.

Make sure that changes are listed in [CHANGELOG.md](https://github.com/ihart-mhc/ihart/blob/master/CHANGELOG.md) (see [this site on changelogs](http://keepachangelog.com/en/0.3.0/)). The server uses [semantic versioning](http://semver.org/).

## Resources
### iHart pages
* [current ihart page](http://ihart-mhc.github.io/)
* [cs240, interactive media, and iHart](http://wiki.cs.mtholyoke.edu/mediawiki/cs240/index.php/Resources)
* [old page on iHart](http://minerva.cs.mtholyoke.edu/ihart/links.html)
* [old page on previous ihart development](https://sites.google.com/a/mtholyoke.edu/the-care-and-keeping-of-ihart/)

### Development in general
* [opencv reference docs](http://docs.opencv.org/index.html)
* [opencv on github](https://github.com/itseez/opencv)