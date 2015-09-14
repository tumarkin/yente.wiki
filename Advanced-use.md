### Overview 

*yente* consists of three parts: 

1. A preprocessor that transforms text via phonetic algorithms and/or word (phonetic code) length truncation. 
2. A matcher that finds matches based on word rarity (cosine similarity with an inverse density function) and allows for misspellings. 
3. An output control that provides a certain number of results and/or restricts results based on scores.

Each of these may be customized as described below.


### Preprocessing

### Matching

### Output

### Multicore support

*yente* supports multicore computers to enable faster processing time through the use of parallel processing. Multicore support should be enabled at the end of a command using `+RTS -NX`, where `X` specifies the number of cores you wish to use. For example:

> `yente FROM-FILE TO-FILE -o OUTPUT-FILE +RTS -N4`

would run *yente* using four cores. Cores should be actual, not virtual cores. Given the current implementation, the  processing speed is not directly proportional to the number of cores.