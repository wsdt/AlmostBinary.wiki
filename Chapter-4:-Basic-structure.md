# The skeleton
Each **.abin**-program has to contain at least one Main-method, which is the entry-point of your program. Each .abin-file does need to have at least the following structure. 

**Untranslated program**
```
function Main() 
{ 
}
```

**Translated program**
```
0110011001110101011011100110001101110100011010010110111101101110 01001101011000010110100101101110 0010100000101001
01111011 
01111101
```

## External libraries
You got to know all available key-words/tokens in [Chapter 1](https://github.com/wsdt/AlmostBinary/wiki/Chapter-1:-Get-Started). To write some useful programs you will need at least some basic functionality like printing a string to the console or waiting for user input. 

The **system**-library contains the most important methods to perform basic actions. Available functions: 
- **Print("hello world")**: Prints values to the console.
- **PrintLine("hello world with new line")**: Prints values to the console and adds a new line.
- **Read()**: Reads a value from the stack.
- **ReadLine()**: Reads a line from the stack.
- **InputString()**: Waits for user input and returns the inputted value.

To use those functions, you'll have to import the library at the beginning of the file. 

**Original strings**
```
import system
```

**Translated strings**
```
011010010110110101110000011011110111001001110100 011100110111100101110011011101000110010101101101
```

