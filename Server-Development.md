## Development Requirements

- Python 2.7
    - Make sure you have Tkinter: `import Tkinter` should not give any errors.
- openCV (library required for running the server source code, currently 2.4.x, *not* 3.x)
    - [install with homebrew on OS X](https://jjyap.wordpress.com/2014/05/24/installing-opencv-2-4-9-on-mac-osx-with-python-support/). OS X/MacOS now require the extra step of editing your .bash_profile to include the line `export PYTHONPATH=$PYTHONPATH:/usr/local/lib/python2.7/site-packages`. You may have to `touch ~/.bash_profile` to create the file before editing it.
    - [install on Windows](http://docs.opencv.org/2.4/doc/tutorials/introduction/windows_install/windows_install.html) -- openCV requires the numpy library as well, which requires extra installation
    - alternatively, you can use Anaconda and install the [opencv package](https://anaconda.org/menpo/opencv)
- PyInstaller (module required for exporting the server to an executable app, currently 3.1)
    - this can be installed with [pip](https://pip.pypa.io/en/stable/): `pip install pyinstaller`

## Development
The server source files live in server/src. It can be run as `python server.py`. If you get import errors, refer to the above development requirements on what you might be missing.

Exporting new versions of the server with PyInstaller uses the `cvServer.spec` file; if PyInstaller was installed via pip, you can use `pyinstaller cvServer.spec` (from the server/src folder) to export a new version.

When new versions have been exported, come to GitHub and tag new releases so that they can be downloaded.

Make sure that changes are listed in [CHANGELOG.md](https://github.com/ihart-mhc/ihart/blob/master/CHANGELOG.md). The server uses [semantic versioning](http://semver.org/).

## Resources
#### iHart pages
* [cs240, interactive media, and iHart](http://wiki.cs.mtholyoke.edu/mediawiki/cs240/index.php/Resources)
* [old page on iHart](http://minerva.cs.mtholyoke.edu/ihart/links.html)
* [old page on previous ihart development](https://sites.google.com/a/mtholyoke.edu/the-care-and-keeping-of-ihart/)
* [current ihart page](http://ihart-mhc.github.io/)
* [jekyll, which is used on the above website](http://jekyllrb.com/docs/usage/)

#### Development in general
* GUIs and OpenCV together:
    * [python tkinter](https://wiki.python.org/moin/TkInter)
    * [opencv and qt4](http://www.iesensor.com/blog/2014/06/15/using-opencv-in-qt4-gui-using-python/)
    * [pyqt](http://www.riverbankcomputing.co.uk/software/pyqt/intro)
    * [more about opencv and qt](http://develnoter.blogspot.com/2012/05/integrating-opencv-in-qt-gui.html)
    * [opencv and wxpython](http://stackoverflow.com/questions/14804741/opencv-integration-with-wxpython)
    * [wxpython](http://www.wxpython.org/)
    * [buttons and opencv?? ????](http://calumk.com/blog/Dissertation%20-%20Python%20and%20OpenCV%20-%20Creating%20a%20GUI/)
* [opencv reference docs](http://docs.opencv.org/index.html)
* [opencv on github](https://github.com/itseez/opencv)