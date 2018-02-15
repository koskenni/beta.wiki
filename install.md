# Installing beta.py on your computer

You need a Python 3 system in order to install beta.py. A fairly recent one is recommended: at least version 3.5 is good but probably also any version from 3.3 on.  On many computers a version of Python 3 is already installed. If you need to install or upgrade, see [[separate instructions|python]] in this wiki and elsewhere in the net. 

## Getting the by cloning

If you are a programmer and you know what *git* is, you are advised to load beta.py by cloning the koskenni/beta by executing the following commands on your computer:

    $ cd
    $ mkdir github
    $ cd github
    $ git clone https://github.com/koskenni/beta.git

See the Github help for further instructions. If you choose to clone the beta project, it will be very simple to get new and updated versions of beta.py by simply a `$ git pull` command.

## Downloading just the beta.py file

If you are not a programmer or not familiar with git, you can download only the beta.py file (which is sufficient for many purposes).  Use your browser or the wget program e.g. in Gnu/Linux, Unix or Mac iOS to) load it from:

    https://raw.githubusercontent.com/koskenni/beta/master/beta.py

## Direct use of the file

You can put the beta.py file anywhere you like.  If you have used git clone for getting it, the file might ve in e.g. in your `~/github/beta/` directory. In order to execute it, you need to call python3 and give the full path of the beta.py file, e.g.:

    $ python3 ~/github/beta/beta.py myrules.py

## Proper installation

You can make the using of beta.py more convenient through the following steps:

1. First you must find out the full path of the python3 you are using (here on a Mac iOS):

        $ which python3
        /Library/Frameworks/Python.framework/Versions/3.5/bin/python3.5

2. Copy the beta.py file in your `~/bin` directory:

        $ cp beta.py ~/bin/beta.py

3. Modify the first line of the betaa.py file to include the result from step 1 in it:

        #!/Library/Frameworks/Python.framework/Versions/3.5/bin/python3.5

4. Make the copy of the beta.py executable:

        $ chmod +x ~/bin/beta.py

Now you can call the beta just like a normal program, e.g.:

    $ beta myrules.bta


