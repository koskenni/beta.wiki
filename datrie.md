# How to install datrie

The beta.py program depends on a package *datrie*, see [[Python Package Index|https://pypi.python.org/pypi/datrie]] (PyPI).  The package *datrie* implements so called *tries* or letter trees ([[trie|https://en.wikipedia.org/wiki/Trie]]) very efficiently which is essential in the Beta algorithm.  Thanks to it, beta.py can handle grammars with thousands of rules in an efficient manner. 

The package *datrie*  can be loaded for global use (if you have the priviliges) by using a command:

    $ python3 -m pip install datrie

which works for Python 3.4 or later, or (again if you have sufficient privliges)

    $ pip3 install datrie

where you have to first install pip by some means specific to your system.

If you are using a server for which you have only normal user privileges, you might use the following command in order to install datrie in your home directory:

    $ pip3 install --install-option="--prefix=$HOME/.local" datrie

You can use such a local installation just as easily as a global installation.  The only difference is that other users on the same computer must install their own copies.
