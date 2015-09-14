**Basic use**

> `yente FROM-FILE TO-FILE -o OUTPUT-FILE`

**Getting help**

> `yente --help`

**Filtering matches based on score**

Requiring a minimum match score _M_

> `yente FROM-FILE TO-FILE -o OUTPUT-FILE --minimum-match-score=M`


**Getting multiple matches**

The best _N_ matches with ties

> `yente FROM-FILE TO-FILE -o OUTPUT-FILE --number-of-results=N --include-ties`

or 

> `yente FROM-FILE TO-FILE -o OUTPUT-FILE -nN -i`


**Getting the best _N_ matches with ties, with all matches exceed a minimum score _M_ (this will provide less than _N_ matches if an insufficient number exceed _M_)**

> `yente FROM-FILE TO-FILE -o OUTPUT-FILE --minimum-match-score=M --number-of-results=N --include-ties`

**Sound-based matching**

For example, using the SoundEx algorithm with a maximum token length of 3 characters:

> `yente FROM-FILE TO-FILE -o OUTPUT-FILE --phonetic-algorithm=SoundEx --max-token-length=3`

**Matching with misspellings**

The misspelling penalty factor is described in [Advanced use](advanced-use). It is a positive floating point number. Low value allow for misspellings while high values are relatively intolerant of misspellings. 

> `yente FROM-FILE TO-FILE -o OUTPUT-FILE --misspelling-penalty=2`

**Approximate sound-based matching**

An approximate sound based algorithm (SoundEx preprocessing with a misspelling allowance)

> `yente FROM-FILE TO-FILE -o OUTPUT-FILE --misspelling-penalty=2 --phonetic-algorithm=SoundEx --max-token-length=3`




  