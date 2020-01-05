Label files are files used to define names that should appear in various places in the disassembly. They can define names for specific addresses, data types, segments and more.

# Concepts
## Sections

Label files are organized in sections. A section is started with the name of the section, followed by a colon ':' and a newline. Sections extend until either another section is started, or the end of the file is reached. Currently, there exist four different secions that can be used in label files: 
```
include: 
# include section

segments:
# segments section

labels:
# labels section

comments:
#comments section
```
Sections can be in any order, they can be missing and there can be multiple of the same section. The purpose of sections is to determine how the data inside them should be interpreted.

## Comments
If you want to take notes or annotations inside the label file, you can do so by using a comment. Comments start with `#` and extend until the end of the line. These comments are different from the comments declared in the `comments:` section. `#`-comments will be ignored when reading the label file. `comments:`-comments will appear at their assigned position in the disassembly. Do not get these two confused!

## Address Expressions
Most lines in a label file start with an **address expression**, which defines at which points in the disassembly this line should take effect. The most basic address expression is a simple **address literal**. There are several ways to write a literal depending on which base you want:

|       Hex| Decimal|     Octal|         Binary|
|---------:|-------:|---------:|--------------:|
|  **0x**b5|     181|  **0**265| **0b**10110101|
|  **0X**b5|        |          | **0B**10110101|
|       $b5|    &181|      @265|      %10110101|
|   b5**h**|181**d**|  265**o**|  10110101**b**|
|   b5**H**|181**D**|  265**O**|  10110101**B**|
|          |        |  265**q**|               |
|          |        |  265**Q**|               |

Two address literals can be combined using the `..` operator to form an **address range**:
```
# <start> .. <end>
$0100 .. $01ff
```
This range includes all addresses from `$0100` up to and including `$01ff`. An alternative way to specify this range is to use a start address and length:

```
# <start>(<length>)
$0100($100)
```
Address expressions can also contain identifiers which represent previously declared addresses. Identifiers are automatically created every time a label or segment is declared. For single labels the identifier evaluates to the address of that label. For ranged labels and segments, the identifier evaluates to the start of the range or segment.

Identifiers are most usefull when doing arithmetic. Label files support the basic operators `+,-,*,/,%` as well as parenthesis `()`. As an example, lets assume we have declared two labels `init` and `test` like this:

```
labels:
$0100    init
$0200    test
```
Now we can define more labels that are based on them:
```
init + 1    # evaluates to $0101
init - $10  # evaluates to $00f0
init + test # evaluates to $0300
init * 5    # evalues to $0500
(init + 1) * 5    # evalues to $0505

init .. test # address range from init to test
```
## Operator Precedence

|Level |Operator | Name |
|------|---------|------|
|1     |*, /, %  |multiply, divide, modulo|
|2     |+,-      |add, subtract|
|3     |.., ()   |address range operators|