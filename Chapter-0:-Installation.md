# Installation
To compile any .abin- and run .wsdt-files, you'll have to install the AlmostBinary Universal package which contains the runtime, compiler and Binarify.

In general you'll find all necessary installation files under the [**release-section**](https://github.com/wsdt/AlmostBinary/releases).

## AlmostBinary Universal
Simply download the latest stable version of the AlmostBinary Universal installer on the [**release page**](https://github.com/wsdt/AlmostBinary/releases). 
After installation you can open a new console and start your Geek-journey. 

### Compile .abin-files
```
AlmostBinary_Compiler.exe -f "./helloworld.abin"
``` 
***

### Execute .wsdt-files
```
AlmostBinary_Runtime.exe -f "./helloworld.wsdt"
``` 
***

### Binarify
For more information refer to the [Binarify-section](https://github.com/wsdt/AlmostBinary/wiki/Chapter-2:-Binarify).

```
AlmostBinary_Binarify.exe  --to-binary "my text, or whatever"
AlmostBinary_Binarify.exe --to-string "0000000000000000000000000000000001001101011000010110100101101110"
``` 