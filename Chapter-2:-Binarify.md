As stated in [Chapter 1](https://github.com/wsdt/AlmostBinary/wiki/Chapter-1:-Get-Started) all key-words are converted from regular strings to binary. The last chapter listed all available key-words and their corresponding translations. 

## Introduction
As identifiers, values (e.g. strings, numbers, ...) can be completely arbitrary, we need a simple way to convert our human-readable strings to binary (and reverse). 

To solve this issue, I've created a simple command-line tool called **[Binarify](https://github.com/wsdt/AlmostBinary/tree/master/AlmostBinary_Binarify)**. 

It's actually quite simple to convert identifiers, strings, numbers,... to binary. 

Binarify takes at least 2 arguments. The first argument defines whether to convert binary back to the original string or strings to binary. All subsequent parameters are your values which should be translated. 

### Parameters: 
* **--to-binary**: Converts strings to binary.
* **--to-string**: Converts binary back to the original string.

### Examples
- AlmostBinary_Binarify.exe --to-binary "hello world" 7362 Main
- AlmostBinary_Binarify.exe --to-string "01001101011000010110100101101110" "01111101"

Binarify will print all converted values to the console.

### Installation
Binarify is included with the Compiler and is automatically added to the environment variables. 