To use **dsm85**, you always have to run a command which has the following form:

```
dsm85 [options*] <input-file>
```
The options always have to come before the file you want to disassemble. To get a quick reference, you can run **dsm85** without any input file which will print the build-in documentation.

The input file always has to be the final argument passed to the command. Any arguments after it will be ignored. If the input file does not exist, **dsm85** will print an error message and exit.

Every option has a long form which is preceeded by `--`. Some options additionally have a short form which is preceeded by a single `-`. Both forms work identically and can be interchanged with each other.

If the same option is provided multiple times with different values, the value furthest to the right will be used.

***

Following is the complete list of all the options available for **dsm85**:

* `-h` or `--help`<br>
Print the build-in documentation. This is also the default option when no input file is given or when there is an error in any of the other arguments.

* `-o <filename>` or `--output <filename>`<br>
Sets the file that the disassembly will be written to. `<filename>` should be the path to a file accessible to **dsm85**. If the file does not already exist, it will be created. If this option is **not** given, the output file will have the same name as the input file, but with the file extension `.lst`.<br>
**Example:** The following command will read the binary file `myBinary.com` and write the disassembly to `disasm.lst`:
```
> ./dsm85 -o disasm.lst myBinary.com
```
If no output file is given, **dsm85** will write to a file with the same name as the input file. This means the following two commands are identical:
```
> ./dsm85 myBinary.com

> ./dsm85 -o myBinary.lst myBinary.com
```

* `-l <filename>` or `--labels <filename>`<br>
Sets from which file the labels should be read from. `<filename>` should be the path to a file accessible to **dsm85**. If the file does not exist, **dsm85** will print an error message. If the label file is ill-formed, a message describing the error will be output. In both cases, **dsm85** will exit immediately after.<br>
**Example:** The following command will read the binary file `myBinary.com`, write the disassembly to `disasm.lst` and use the labels defined in the label file `myLabels.txt`:
```
> ./dsm85 -l myLabels.txt -o disasm.lst myBinary.com
```

* `-a` or `--address`<br>
Includes addresses of each instruction in the disassembly. Essentially, it changes the disassembly from looking like this:
```
j0000:  MVI B,#b9
        MOV A,B
        STA $27ff
        LDA $27ff
        CMP B
        JNZ j0000
...
```
  to this:
```
$0000    j0000:  MVI B,#b9
$0002            MOV A,B
$0003            STA $27ff
$0006            LDA $27ff
$0009            CMP B
$000a            JNZ j0000
...
```
The addresses of the instructions are printed at the beginning of each line.

* `-s <address>` or `--start <address>`<br>
Specify the offset in the file from where **dsm85** should start reading. If this option is omitted, the default value of `$0000` will be used. This option also has an effect on the base address used for disassembling. See the section for `-b` for further details.<br>
`<address>` has to be a single address literal, defined in the same way as in label files. **dsm85** will accept many different forms of address literals in different bases.<br>
**Example:** All of the following examples are equivalent and start reading at file offset 256 (decimal):
```
// hexadecimal
> ./dsm85 -s $0100 -o disasm.lst myBinary.com

//decimal
> ./dsm85 -s 256 -o disasm.lst myBinary.com

//octal
> ./dsm85 -s 400o -o disasm.lst myBinary.com

// binary
> ./dsm85 -s 0b100000000 -o disasm.lst myBinary.com
```

* `-e <address>` or `--end <address>`<br>
Sets the offset in the file where **dsm85** should stop reading. Note that the end address is inclusive, in that the byte at the given address will still be read. If this option is omitted, **dsm85** will read until the end of the input file. Similarly, if the given offset is larger than the size of the input file, **dsm85** will stop reading at the end of the file. `<address>` should be an address literal, similar to `-s`.<br>
If this option is used together with the `-n` option, `-e` will take priority and the value of the `-n` option will be ignored.<br>
**Example:** If we assume that our input file is 256 bytes long, the following commands are all equivalent:
```
> ./dsm85 -e $100 -o disasm.lst myBinary.com
> ./dsm85 -e $FF00 -o disasm.lst myBinary.com
> ./dsm85 -o disasm.lst myBinary.com
```
And the following command will read up to and including file offset 0x7f
```
> ./dsm85 -e $7f -o disasm.lst myBinary.com
```

* `-n <integer>` or `--length <integer>`<br>
Sets the number of bytes that should be read from the input file. This option can be used instead of `-e`. `<integer>` should be written in the same way an address literal would be written. If both this option and `-e` are omitted, the default value of `-e` will take effect and the input file will be read until the end. Similar to `-e` if the supplied value is to large, **dsm85** will stop reading at the end of the input file. To calculate the equivalent value for the `-e` option, simply add the value for `-n` to the value of `-s` and subtract 1.<br>
**Example:** These two commands are equivalent:
```
> ./dsm85 -s $0100 -n $100 -o disasm.lst myBinary.com
> ./dsm85 -s $0100 -e $01FF -o disasm.lst myBinary.com
```

* `-b <address>` or `--base <address>`<br>
Sets the address of the first instruction of the input file. All other addresses are then counted up from there. The default value of the `-b` option is whatever value was supplied to the `-s` option. That also means that if neither `-b` nor `-s` are supplied, the default value of `-s` will take effect and also set the value for `-b` to 0. `<address>` should be an address literal similar to `-s` or `-e`.<br>
**Example**:

```
> ./dsm85 -a -o disasm.lst myBinary.com
//Output:
$0000    j0000:  MVI B,#b9
$0002            MOV A,B
$0003            STA $27ff
$0006            LDA $27ff
$0009            CMP B
$000a            JNZ j0000
...

> ./dsm85 -a -b $01f0 -o disasm.lst myBinary.com
//Output:
$01f0            MVI B,#b9
$01f2            MOV A,B
$01f3            STA $27ff
$01f6            LDA $27ff
$01f9            CMP B
$01fa            JNZ j0000
...
```
Note that on the second command the jump label disappeared. This is because the jump still goes to address $0000 which is now no longer part of the file.

* `-hw` or `--hwlabels`<br>
This option adds labels for the build-in interrupt vectors of the 8080/8085 CPUs. Note that these labels will take precedence over labels defined in the label file.