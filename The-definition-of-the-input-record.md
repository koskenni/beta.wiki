## 4. LIMITOR: The definition of the input record

The Beta program can process logical records of various lengths,
depending on the need in each case. Such input records can be single
words, clauses, sentences, and physical lines. The type of the input
record is defined by a character set called LIMITOR within the section
CHARACTER-SETS. If no such set is defined, the Beta program assumes that
the delimiter is BLANK, i.e. the empty space. By default, Beta reads in
strings of characters, which are delimited on both sides by (at least
one) empty space or the beginning or end of a line.

If we want to process the input lines as the units, we may define a
LIMITOR set which contains just a '\#' sign. Otherwise the LIMITOR set
contains the characters which delimit the units we want to process. We
might e.g. want to process each sentence as a unit. We may use
punctuation marks such ('.', ';', '?', '!') as delimiters in the LIMITOR
set. The Beta program, then, reads in units up to the next delimiter,
even if that would be on another line. The delimiters are not part of
the record processed by the Beta program, only the text between the
delimiters. It is obvious that punctuation marks are not always only at
the sentence boundaries but in practice such approximations are quite
useful.

Sometimes there is a need to read in logical records longer than a
sentence. For such tasks the text may be temporarily provided with
special characters, which are defined for Beta as delimiters. Another
and often more natural solution is to keep the record as a single line,
whereby no temporary tagging is needed.

Below are some examples, which show the effect of various delimiters and
their combinations on the input record:

    LIMITOR: BLANK                              (record is a word)
    LIMITOR: #                         (record is a physical line)
    LIMITOR: . ? !       (record is a sentence; narrow definition)
    LIMITOR: . ? ! : ;    (record is a sentence; broad definition)

The present Beta version does not take a paragraph as such as input.
This effect can be achieved by marking first the paragraph boundaries
with a certain character and by defining it as the delimiter. Another
useful convention, for example in corpus texts, is to keep the whole
paragraph as a single line. The advanced program editors, such as those
belonging to the Emacs family, allow the use of lines with the length of
thousands of characters.
