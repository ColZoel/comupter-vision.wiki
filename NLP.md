#### *Under construction* 
---
# Introduction
Natural Language Processing (NLP) helps make OCR and other text more comprehensible. This can be done by adjusting mistakes on the OCR, separating sentences, extracting key information (i.e., names, addresses, keywords), or even serializing the text in a numerical format that can be analyzed quantitatively. 

Here I will explain some common means of NLP, including applications of Regex, a looping method to split information, and the BERT model. 

# Regex
Regex is a phenominal package that searches strings for matches on certain patterns.  
<br>For a more complete write-up on Regex, you should visit my colleague's [wiki](https://github.com/haltosan/RA-python-tools/wiki/Regex)

Here is a list of characters used in creating these patterns. 

## Patterns
Special Character List (characters [source](https://www.petefreitag.com/cheatsheets/regex/) and classes [source](https://www.petefreitag.com/cheatsheets/regex/character-classes/))
| Character| Meaning |
|---|---|
| * | Match >= 0 of previous characters
| ? | Match zero or 1 of previous characters 
| + | Match >=1 of the previous
| \ | character escape. Makes special characters regular
| . | wildcard (match with any character)
| ( )| groups charactes
| [] | Match a range of characters
| \| | match this "or" that
| {} | match quantity of characters
| ^ | character starts string (or range negation in [range])
| $ | match end of string 
|[:alpha:]| any letter
|[:upper:]| uppercase letter
|[:lower:]| lowercase letter
|[:digit:]| any digit
|[:alnum:]| alphanumeric
|[:space:]| tab, new line, vertial tab, space
|[:blank:]| space, tab
|[:print:]| printiable characters
|[:punct:]| punctuation
|[:word:]| string of charcters and underscore
|[:ascii:]| ASCII characters, 0-127
|[:cntrl:]| characters that aren't in character classes


Some classes have equivalent statements to help with clarity. 
| long | equivalent | meaning |
|---|---|---|
| [abcde] | [a-e] | look for characters in range
| [0-9] | \d | look for digits 
| [^0-9] | \D | look for anything that is no numeric
| x{n,} | x+ |
| [A-Za-z0-9_] | \w | characters in latin alphabet
| [ \f\n\r\t\v\u00a0\u1680\u2000-\u200a\u2028\u2029\u202f\u205f\u3000\ufeff] | \s | single white space |
| | \t |horizontal tab |
| | \r | carriage return | 
| | \n | linefeed | 
| | \v | vertial tab | 
| | \f | form=feed | 
| | [\b] | backspace | 
| | \0 | matches NUL | 

for times where order is important, 
| symbol | meaning | 
|---|---|
|x(?=y)| match x if x follows y | 
|x(?!y)| match x if x is not followed by y | 
|(?<=y)x| match x if x follows y |
|(?<!y)x| match x if x does not follow a negative sign |

Quantifiers
|character| |
|---|---|
|x*| x match >=0| 
|x+|x match >=1|
|x?| match x 0 or 1 times|

Using the above, the following patterns could be helpful in identifying personal information. 

|searches|patterns|
|---|---|
| Phone number| ``(\D\d{3}[-\.\s]\d{3}[-\.\s][-\.\s]?\d{4}\|\(\d{3}\)\s*\d{3}[-\.\s][-\.\s]?\d{4}\|\D\d{3}[-\.\s][-\.\s]?\d{4})``|
|zip code|``(\d{5}\|\(\d{5}\))``|
|date (month day, year)|``(P<month>Jan\|Feb\|Mar\|Apr\|May\|Jun\|Jul\|Aug\|Sep\|Sept\|Oct\|Nov\|Dec\|January\|February\|March\|April\|May\|June\|July\|August\|September\|October\|November\|December)\.? (?P<day>\d{1,2}), (?P<year>\d{4})``| 
|name|``(?P<firstNames>(?:[\'\"]?[A-Z][\'\"A-Za-z]+ )+(?:[A-Z]. )*)(?P<lastName>[A-Z][\'A-Za-z]+)``|
|city, state)| ``(?P<city>(?:[A-Z][-\'A-Za-z ]+)+), (?P<state>(?:\s?[A-Z][-\'A-Za-z]+)+)``|
|proper nouns| ``(?P<properNouns>(?:[A-Z][A-Za-z']* ??){2,})``|

There are 'firstNames' and 'lastName' groups 

## Other Resources
This is not an extensive list of patterns or functions in regex. the following sites could be beneficial. 
<br>[library](https://docs.python.org/3/library/re.html) 
<br>[python how-to](https://docs.python.org/3/howto/regex.html) 
<br>[python docs](https://docs.python.org/3/library/re.html)



# Loop through each character



# BERT 