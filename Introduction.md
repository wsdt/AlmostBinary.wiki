# Almost Binary
## Introduction
Almost Binary is a new esoteric programming language. Almost Binary is a hybrid language and compiles your code to WSDT-Code (yeah, I didn't find a better name) which is then executed in a lean runtime.

The compiler takes **.abin**-files which consist of 0s, 1s and whitespaces. Every other character will be ignored (e.g. new lines, tabs) or cause an unexpected-token exception. Thus, .abin-files will be compiled to **.wsdt**-files, which are then interpreted by the Almost Binary-Runtime. 

## What's the magic?
As you can imagine, .abin files are just some pseudo binary code. You could consider it as high-level binary as it comes without any of the difficulties known from e.g. the lowest TCP-IP layers. This means you can actually code quite complex programs with Almost Binary as it uses high-level keywords known from popular programming languages and doesn't directly map to Assembly. 

I'm sometimes bad at explaining, but here all underlying tokens/key-words: 
1. import
2. function
3. if
4. elseif
5. else
6. repeat
7. return
8. \+
9. \-
10. \*
11. \/
12. ==
13. !=
14. =
15. (
16. )
17. {
18. }
19. ,
20. .
21. "your string"
22. ~103~
23. identifier

