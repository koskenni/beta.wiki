# Characters used by beta.py and their coding

The beta.py is implemented in **Python 3** which uses internally **[[Unicode|https://unicode.org]] coding** which includes, in principle, all characters used by any (established and still used) writing system, see also [[the article in Wikipedia|https://en.wikipedia.org/wiki/Unicode]].  Many modern systems and programming languages have gone over to Unicode which has a parallel standard, ISO/IEC 10646. At the same time the use of eight-bit codings, such as Latin-1/ISO 8859-1 is fading away.

In files, the Unicode characters are usually encoded according to **UTF-8** scheme, where characters are stored in one or several bytes.  Typically, English letters and punctuation characters are stored in one byte, and any other national characters such as *é, ü, ö, þ* require two bytes (even if they had an one-byte code in Latin-1).

Thus, both the beta rule grammars and the input data to beta.py have to be in Unicode UTF-8.  If the input is Latin-1 with characters whose code value is 128 or higher, a Python program like beta.py will produce a cryptic **error message** such as:

    $ python3.5 beta.py -r foo.bta
    Traceback (most recent call last):
      File "beta.py", line 342, in <module>
        read_beta_grammar(args.rules, args.verbosity)
      File "beta.py", line 274, in read_beta_grammar
        for line in f:
      File "/Library/Frameworks/Python.framework/Versions/3.5/lib/python3.5/codecs.py", line 321,
        in decode (result, consumed) = self._buffer_decode(data, self.errors, final)
    UnicodeDecodeError: 'utf-8' codec can't decode byte 0xf6 in position 117: invalid start byte

The last line of the error message tells the reason.

When in doubt, you can **find the coding of a file** by using the `file` command, in this case it concludes that it is Latin-1/ISO-8839-1, i.e. eight-bit coding:

    $ file foo.bta
    foo.bta: ISO-8859 C++ program text

If your data or rule grammars happens to be in eight-bit Latin-1/ISO-8859-1 code, in Gnu/Linux and in Mac iOS, you can **convert the coding** with a command:

    $ iconv -f iso8859-1 -t utf-8 < old-file.txt > new-file.txt

On Emacs, one may also convert the coding by loading in the Latin-1 encoded file, telling Emacs that the buffer is to be saved as UTF-8 by a command:

    ^X RET F utf-8-unix

The buffer will be saved (ˆX ^S) in Unicode UTF-8 encoding which is exactly what one wanted.