#### *Under construction* 
---
# Introduction
Natural Language Processing (NLP) helps make OCR and other text more comprehensible. This can be done by adjusting mistakes on the OCR, separating sentences, extracting key information (i.e., names, addresses, keywords), or even serializing the text in a numerical format that can be analyzed quantitatively. 

Here I will explain some common means of NLP, including applications of Regex, a looping method to split information, and the BERT model. 

# Regex
Regex is a phenominal package that searches strings for matches on certain patters. 

Here is a list of characters used in creating these patterns. 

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

Groups:



# Loop through each character

# BERT 