This page is aimed to quickly get you started with using **dsm85**. It contains basic information on most features and describes the general workflow when disassembling. For more information on specific topics, please check the corresponding pages on the side bar.

## Basic usage

**dsm85** is a command-line tool. When you want to disassemble a binary file, you simply run the executable from the command line and supply the file you want to disassemble as an argument.

```
> .\dsm85.exe binary_file.dat
```

This will produce the output file `binary_file.lst`, which contains the disassembly. If you want to write the disassembly to a particular file, you can specify that file's name with the `-o` option. Assuming that the disassembly should be written to a file called `output.lst`, the command becomes

```
> .\dsm85.exe -o output.lst binary_file.dat`
```

If no output file is specified, **dsm85** will write the output to a file with the same name as the input file and the ending `.lst`.

***

Often it is useful to know the address of each instruction when working with a disassembly. To add the address column to the output, simply add the `-a` option:

```
> .\dsm85.exe -a -o output.lst binary_file.dat`
```

## Specifying offsets

Sometimes you don't want to disassemble the whole file, but are only interested in a portion of it. To tell **dsm85** that you only want to have a specific portion of your binary file disassembled use the `-s`, `-e` and `-n` options.

`-s` sets the starting offset and `-e` sets the ending offset. Note that the `-e` option is inclusive, as in the byte at the given end offset will be part of the output. For example, to disassemble a file from offset `$0100` up to offset `$03ff` run:

```
> .\dsm85.exe -s $0100 -e $03ff -o output.lst binary_file.dat`
```

The third option `-n` can be used instead of `-e` to specify the end offset. While `-e` denotes the file offset where the disassembly should end, `-n` denotes the number of bytes that should be read from the input file. This means the following is equivalent to the previous command:

```
> .\dsm85.exe -s $0100 -n $300 -o output.lst binary_file.dat`
```

## Creating a basic label file
Up until now **dsm85** only produced nondescriptive jump labels and address literals. However, to properly analyse a binary, it is essential to have descriptive names of functions, addresses and more. To give names to all of these things, **dsm85** uses additional files called label files. A label file contains information on which names should appear at which part of the disassembly.

A label file can have multiple different sections. For now, let's focus on the `labels` section which is the most important. To start a `labels` section, write the following:

```
labels:

```
Note that the newline after `labels:` is mandatory. Now you have a space where you can define all the labels you need. Each section of a labels file extends to the beginning of the next section or the end of the file. To declare labels, you enter the address of the label followed by the label itself. Here we declare two labels at 0x0040 and 0x0080:

```
labels:
$0040    my_label
$0080    my_second_label
```

And from now on, every time an instruction uses one of these addresses, the address will be replaced by `my_label` or `my_second_label`. There are a couple things to note about labels:
* Each label has to be declared on its own line. You can not declare multiple labels on the same line.
* Labels can only contain alphanumeric characters (A-Z, a-z and 0-9) and underscores. Additionally, the first character of the label must not be a number.
* There has to be at least one character of whitespace between the address and the label.
* If there are multiple labels with the same address, labels declared later in the file will supersede labels declared earlier in the file.

To tell **dsm85** to use the newly created labels, you have to use the `-l` option to supply the label file. Assuming our label file is called `my_labels.txt`, the command becomes:

```
> .\dsm85.exe -l my_labels.txt -o output.lst binary_file.dat`
```

***

Of course not everything can be expressed with just labels. That's why you can also declare comments, which are basically text that appears at specific addresses of the output. To add a comment, you have to start a comment section in the label file by writing

```
comments:

```
Again, the newline at the end is mandatory. This section work essentially the same as the labels section, as in you first write the address of the comment and then the comment itself. Comment text always has to be enclosed in quotation marks. For example, a comment could look like this:

```
comments:
$00b5    "Haxing starts here"
```

***

Finally, you can also write comments in the label file itself. These can appear at any point in the file and are ignored by the parser. A label file comment starts with `#` and extends until the end of the line. Do not confuse these with the comments that actually appear in the disassembly:

```
comments:
$00b5    "Haxing starts here"
$00cc    "This will show up in the disassembly"
# and this won't
```
