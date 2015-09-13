Advanced use
yente consists of three parts: 1. A preprocessor transforms text via phonetic algorithms and/or word (phonetic code) length truncation. 2. A matcher that finds matches based on word rarity (cosine similarity with an inverse density function) and allows for misspellings. 3. An output control that provides a certain number of results and/or restricts results based on scores.

Preprocessing

Matching

Output

Multicore support

Examples

Best practices
Examples
Basic usage: yente FROM-FILE TO-FILE -o OUTPUT-FILE
FAQ
Why use Haskell?

What's with the name?

Where do those strange names in the examples come from?

Are there any planned improvements?

Performance
Subgroup matching (allow for searching of names that belong to a shared group)
Full unicode support