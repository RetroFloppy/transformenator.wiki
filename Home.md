# Transformenator
Transformenation is something that should be possible to do with some rudimentary shell scripting. You should be able to run a binary file through sed or awk and have byte sequences change to different byte sequences.

But you can't. Maybe that's why you're here. Transformenator can help.

It turns out that this is really, really useful when faced with files from ancient word processors, for example. They used all kinds of crazy binary annotations within a file (this is before the days of text markup, remember). With Transformenator, it's easy to swap out those binary annotations for HTML or RTF tags that all of a sudden make those ancient files readable again, maybe even with their original formatting and highlighting intact. Many samples come built into Transformenator that can make such file conversions easy.

The list of these samples is available in git at [this link](https://github.com/RetroFloppy/transformenator/tree/master/src/org/transformenator/transforms).

## Useage
Invoke the transformenator Java jar file from any command line, ant script, or what have you. A set of rules (comprising a _transform_) are applied to the input file and written to the output file. You can use one of the included sample transforms, and you can write your own as simply as creating a text file.

For example: `java -jar transformenator.jar `_`transform infile outfile`_

Where:  
_`transform`_ is the name of a file containing the set of transformations you want to make  
_`infile`_ is the original file  
_`outfile`_ is the resulting file after making all transformations  

## Example
Say you have the file below named `infile`, and we might inspect its contents as represented in a typical hex editor:

```
(Offset) (Hex data)                               (ASCII representation)
-------- ---------------------------------------  ----------------
0000000: 6162 6364 0000 6566 6768 696a 1a67 6574  abcd..efghij.get
0000010: 2072 6964 206f 6620 6d65 210a            rid of me!.
```

Say we want to change the hex zeroes in the middle to spaces, and eliminate anything after the End Of File character (0x1a). We can create a transform file named `transform` to do just that:

```
; Convert nulls into spaces
00 = 20
; ASCII EOF character really means EOF
1a = "{@@<FiLe_EoF>@@}"
```

So, we run `infile` through the `transform` file and send the output to a file named `outfile`:

`java -jar transformenator.jar transform infile outfile`

The resulting `outfile` looks like this now in a hex editor:

```
(Offset) (Hex data)                               (ASCII representation)
-------- ---------------------------------------  ----------------
0000000: 6162 6364 2020 6566 6768 696a            abcd  efghij
```

Observe that nulls became spaces, and other trailing stuff after the EOF character has been removed.

## Further Reading
* Actions you can take in your own transform files: [Transform Specification](Transform-Specification)  
* Examples of transform files included with Transformenator: [Internal Transforms](https://github.com/RetroFloppy/transformenator/tree/master/src/org/transformenator/transforms)  
* Extra tooling Transformenator is capable of: [Utility Functions](Utility-Functions)