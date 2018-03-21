The transformenator project includes several supporting utilities. Each is invokable with a Java command like this:

`java -cp transformenator.jar org.transformenator.util.TransformFile `_`transform infile outfile`_

There are supporting batch file/shell scripts, `transformutil.bat/.sh`, that simplify the invocation of all of these utilities.  So the same utility can also be invoked like this:

`transformutil TransformFile `_`transform infile outfile`_

### TransformFile
Apply _`transform`_ to a single file - the default operation of `transformenator.jar`.

`TransformFile `[_`transform`_](Transform-Specification)_` infile outfile`_

### TransformDirectory
Apply _`transform`_ to all files in the _`in_directory`_ filesystem tree recursively, placing results in the _`out_directory`_ filesystem.  Required subdirectories will be created to mirror the _`in_directory`_ directory tree.

`TransformDirectory `[_`transform`_](Transform-Specification)_` in_directory out_directory`_

### TransformDirectory - Fix Filename Anomalies
Convert dodgy chracters in filenames (unicode, etc.) to PC-DOS-legal characters in a filesystem tree recursively. Files are renamed in place.

`TransformDirectory fix_filenames `_`in_directory`_

### CreateLwpMacro
Creates a Lotus Word Pro macro (lotus2word.lss) to feed to that word processor to transform all files in a filesystem to Word .doc format.

`CreateLwpMacro `_`in_directory out_directory`_

### Dmk2Raw
Convert DMK disk image file to raw data.  Autodetects DEC RX01 format and halves resulting image.

`Dmk2Raw `_`infile outfile`_

### DOSImage
View or update the BIOS Parameter Block (BPB) to older DOS disk images to make them mountable - fixes those pesky "no mountable filesystems" errors, also removes the [Stoned](http://en.wikipedia.org/wiki/Stoned_%28computer_virus%29) and [Michelangelo](https://en.wikipedia.org/wiki/Michelangelo_%28computer_virus%29) viruses from boot blocks.

`DOSImage display `_`infile`_

(or)

`DOSImage update `_`infile outfile`_` [force160|180|320|360|360a|1200]`

### ExtractAdministrativeSystemFile
Extract file from a IBM 5520 Administrative System disk image.

`ExtractAdministrativeSystemFile `_`infile outfile`_

### ExtractCPTFiles
Extract files from CPT word processor disk image.

`ExtractCPTFiles `_`infile [out_directory]`_

### ExtractCSV
Extract fixed-length records from a file as comma separated values (see _`csv-transform`_ specification [here](CSV-Transform-Specification)).

`ExtractCSV `[_`csv-transform`_](CSV-Transform-Specification)_` infile outfile`_

### ExtractCTOSArchive
Extract files from the tar-like archive of CTOS (preliminary)

`ExtractCTOSArchive `_`infile [out_directory]`_

### ExtractDisplaywriterFiles
Extract files from Displaywriter word processor disk image.

`ExtractDisplaywriterFiles `_`infile [out_directory]`_

### ExtractEasyWriterFiles
Extract EasyWriter word processing files from a 13-sector Apple II disk image.

`ExtractEasyWriterFiles `_`infile [out_directory]`_

### ExtractEnsoniqFiles
Extract files from an Ensoniq disk image.

`ExtractEnsoniqFiles `_`infile [out_directory]`_

### ExtractHPFiles
Extract files from an HP instrument (not LIF) disk image.

`ExtractHPFiles `_`infile [out_directory]`_

### ExtractIBM8Files
Extract files from an IBM-formatted 8" disk image.

`ExtractIBM8Files `_`infile [out_directory]`_

### ExtractMagiFiles
Extract files from a Magi Major Leaguer 8" disk image.

`ExtractMagiFiles `_`infile [out_directory]`_

### ExtractMemoryWriterFiles
Extract files from a disk image from an unknown word processor, possibly Xerox MemoryWriter.

`ExtractMemoryWriterFiles `_`infile [out_directory]`_

### ExtractNBIFiles
Extract files from an NBI word processor disk image.

`ExtractNBIFiles `_`infile [out_directory]`_

### ExtractOfficeSystem6Files
Extract files from an IBM Office System 6 disk image.

`ExtractOfficeSystem6Files `_`infile [out_directory]`_

### ExtractPanasonicFiles
Extract files from a Panasonic KX word processor disk image.

`ExtractPanasonicFiles `_`infile [out_directory]`_

### ExtractPFSFiles
Extract files from an Apple II PFS:Write disk image.  Files may need to be further post-processed with the `pfswrite_a2` transform, depending on PFS:Write version.

`ExtractPFSFiles `_`infile [out_directory]`_

### ExtractSeawellFiles
Extract files from a Seawell DOS 8" disk image.

`ExtractSeawellFiles `_`infile [out_directory]`_

### ExtractSmithCoronaFiles
Extract files from a Smith-Corona typewriter disk image.

`ExtractSmithCoronaFiles `_`infile [out_directory]`_

### ExtractWangFiles
Extract Wang OIS word processing files from a Wang [disk image](http://wang2200.org/disk_org.html).

`ExtractWangFiles `_`infile [out_directory]`_

### ExtractXerox860Files
Extract files from a Xerox 860 word processor disk image.

`ExtractXerox860Files `_`infile [out_directory]`_

### RevealValdocsEntries
"Un-hide" the CP/M directory entries of files that have a leading byte of 0x60 in a disk image - typical of Valdocs files on Epson QX-10 TPM-II disk images.

`RevealValdocsEntries `_`infile outfile`_
