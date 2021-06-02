## Input Files
All input files are in json format. json is a very standardized format that makes it very easy to parse the input parameters. If you are familiar with python, then you should be familiar with json as it is essentially a giant python dictionary with only a couple of key differences:
- strings are enclosed with double quotes "" and not single quotes ''. That is, `"hello"` is a valid string and `'hello'` is an invalid string
- boolean values (true/false) are lowercased and not upper case. That is `true` and `false`
- `null` is used in place of `None`
Several common mistakes/errors are generated from using ' ', True/False, or None in the input file as well as missing commas. Remember that you need commas to separate elements in the json file just as you would in a python dictionary! Often times, you will get a error message such as
```
json.decoder.JSONDecodeError: Expecting ',' delimiter: line 54 column 2 (char 639)
```
This means that the json parser got to line 54 column 2 and was expecting a comma, but instead got another entry. Typically this means that the line above (or last entry) does not have a comma and thus one shoulw be placed there. 

Note that just as in a python dictionary, the value can take on various types. These types are strings, numbers, lists, dictionaries, and booleans. Hence when describing each parameter on subsequent pages, we will indicate the type that it is in parentheses.