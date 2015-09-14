### Overview 

*yente* consists of three parts: 

1. A preprocessor that transforms text via phonetic algorithms and/or word (phonetic code) length truncation. 
2. A matcher that finds matches based on word rarity (cosine similarity with an inverse density function) and allows for misspellings. 
3. An output control that provides a certain number of results and/or restricts results based on scores.

Each of these may be customized as described below. ``yente --help` will provide a list of all possible options for reference.

### Preprocessing

A phonetic algorithm may be enabled to find words that sound similar. Currently *yente* support [SoundEx](https://en.wikipedia.org/wiki/Soundex) and Phonix. To enable, for example SoundEx, add `-p SoundEx` or `--phonetic-algorithm=SoundEx` to your command.

One may also limit word lengths. To do so, add `--max-token-length=N` to the command. This is most frequently done with phonetic algorithms. Doing so essentially emphasizes the initial sounds in a word when matching. For example to use SoundEx with a 3 character sound represent, run *yente* with the command options:

> `yente FROM-FILE TO-FILE -o OUTPUT-FILE --phonetic-algorithm=SounDex --max-token-length=3`

### Matching

Matching can allow for misspellings. This approach analyzes all possible combinations of the constituent words when comparing names. Each word pair is ranked based on similarity. The best word pairs between any two entities is used for matching. 

Word pairs similarities are computed using a two step procedure:

1. *Raw similarity*: The raw penalty is based on the number of operations (additions, subtractions, deletions and transpositions) are necessary to transform one word to the other using a [Damerau-Levenshtein](https://en.wikipedia.org/wiki/Damerau–Levenshtein_distance) edit distance. The raw penalty is just the number of operations required to transform the words divided by the length of the two words. So, if there are two words, one with 8 letters and one with 10 letters, and 4 operations are necessary, the raw penalty is 0.4 (4/10). 

2. *Scaled similarity*: The raw penalty value is raised to a polynomial power. Doing so allows the user to specify arbitrary levels of misspelling tolerance. The scaled penalty is defined as:

> *Scaled penalty* =  is defined as a raw penalty raised to an exponential. 

Enable misspellings by adding the command `--misspelling-penalty=F` where `F` is a floating point parameter to a penalty function as described below.



Take, for example, the name Burton and its misspelled form Bruton.  

### Output

### Multicore support

*yente* supports multicore computers to enable faster processing time through the use of parallel processing. Multicore support should be enabled at the end of a command using `+RTS -NX`, where `X` specifies the number of cores you wish to use. For example:

> `yente FROM-FILE TO-FILE -o OUTPUT-FILE +RTS -N4`

would run *yente* using four cores. Cores should be actual, not virtual cores. Given the current implementation, the  processing speed is not directly proportional to the number of cores.