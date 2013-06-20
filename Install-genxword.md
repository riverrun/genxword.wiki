## Linux

To run this program, you need to have **Python 2.7** or **Python 3** installed. It will not work with earlier versions of Python.

### Ubuntu-based distros

Open a terminal and run the following commands:

> sudo add-apt-repository ppa:riverrun/genxword

> sudo apt-get update

And then to install the Python 2.7 version:

> sudo apt-get install genxword

Or alternatively, to install the Python 3 version:

> sudo apt-get install genxword3

### Archlinux
There are PKGBUILDs available at <a href="https://aur.archlinux.org/packages.php?ID=53985">genxword-git</a> and <a href="https://aur.archlinux.org/packages.php?ID=58514">genxword3-git</a>.

### Other distros

Click on the zip icon at the top of this page to download the latest version. Open a terminal and run the following commands:

> unzip riverrun-genxword-****.zip

To install the Python 2.7 version:

> cd riverrun-genxword-****/genxword

> sudo ./install_genxword.sh

And for the Python 3 version:

> cd riverrun-genxword-****/genxword3

> sudo ./install_genxword3.sh

### Dependencies

The GUI version depends on pycairo (python-cairo), pygobject (python-gobject or python-gi), python-gi-cairo (if you are using a Debian-based system) and gtksourceview3 (gir1.2-gtksource-3.0). The command line version depends on pycairo and pyobject. Again, you will need python-gi-cairo installed if you are using a Debian-based system.