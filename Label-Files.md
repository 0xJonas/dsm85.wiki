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

Identifiers are most useful when doing arithmetic. Label files support the basic operators `+,-,*,/,%` as well as parentheses `()`. As an example, lets assume we have declared two labels `init` and `test` like this:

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
## Data Types
Data types determine how the bytes of the input file are interpreted. A data type can be associated with segments or labels and affects how the data at the address behind that segment or label is displayed in the disassembly.

| Type | Description |
|------|-------------|
|`code`| Displays the segment as a list of assembly instructions |
|`bytes`| Displays the segment as a sequence of individual bytes. Bytes are printed as a hexadecimal value |
|`words`| Same as `bytes` |
|`dwords_le`| Displays the segment as a sequence of 16-bit double words in little-endian order. Values are printed as hexadecimal values |
|`dwords_be`| Same as `dwords_le`, but the double words have big-endian order |
|`dwords`| Same as `dwords_le`|
|`text`| Interprets the bytes to ASCII characters |
|`ret`| Interprets the bytes as addresses to jump to (e.g. by pushing them onto the stack and calling RET). A label will be created for each 16-bit word with that type.|

The data types `dwords_e`, `dwords_be`, `dwords` and `ret` can not be used with single-address labels, since they require a minimum of 2 bytes of data to form a meaningful value.

Since label files are read once from top to bottom, the data type of any specific address will be the type that got assigned to it furthest down in the label file (by either a label or a segment). If an address never got a assigned a type, it will assume the default type `code`.

## Operator Precedence

|Priority|Operator | Name |
|--------|---------|------|
|1       |-        |unary minus|
|2       |*, /, %  |multiply, divide, modulo|
|3       |+,-      |add, subtract|
|4       |.., ()   |address range operators|

## Identifiers 
Identifiers are created by certain expressions in the label file. In particular, label and segment declarations each also create an identifier that represents the address of the label or the start of a range label or segment. The identifier always has the same name as the label or segment name.

A valid identifier name and, by extension, a valid label or segment name must meet the following criteria:
* It must start with an uppercase or lowercase character or an underscore.
* It can only contain uppercase, lowercase and number characters, as well as underscores.

Identifiers are valid after the line they are declared on. That means that forward references like this are not allowed:

```
labels:
init+5   my_label    # error
$0100    init
```

# Include Section
Include sections specify files that should be imported into the current label file. An include section is started with the line `include:`.

Each line of the include section has the following form:
```
"<path-to-file>" <newline>
```
Including essentially works similar to the `#include` directive of the C/C++ preprocessor. The contents of the referenced file are imported into the current file as if they were declared at that position. That means that all identifiers declared in the referenced file can be used in the current file after the line that included the referenced file.

Example:
```
include:
"labels/foo.txt"
"labels/bar.txt"
```

# Segment Section
Segment sections declare partitions of the binary file. This way you can structure your disassembly in a more intuitive manner. A segment section is started with the line `segments:`.

Each line of a segment section must have the following form:
```
<address-range> [data-type] <identifier> <newline>
```
`<address-range>` specifies the range that this segment spans in the binary. It must be at least 2 bytes long.

`data-type` is an optional specifier to change the data type of the segment.

`<identifier>` specifies the name of the segment.

Some additional notes
* Unlike ranged labels, segments must **not** overlap.
* Any part of the input binary file that is not inside a segment will be formatted as code

Example: The following label file
```
segments:
$0000 .. $00ff    boot
$0100 .. $01ff    init
```
results in the following listing
```
=== Start of boot ===
$0000    JMP $1234
...
$00ff    HLT
=== End of boot ===

=== Start of init ===
$0100    DCX H
...
$01ff    INX H
=== End of init ===
```

# Label Section
Label sections are used to declare labels. These will form the core of your label files. A label section is started with the line `labels:`.

A label declaration has the following form:
```
<address-expression> [<data-type>] <identifier> <newline>
```
`<address-expression>` specifies the address that this label should represent. If this is a range, the label will be declared as a ranged label.

`data-type` is an optional specifier to change the data type of the label.

`<identifier>` specifies the name of the label.

Example: The following label file
```
labels:
$0200    foo_variable
$011f    do_stuff
```
results in the following listing
```
...
$011f    do_stuff: DCX H
$0120              STA foo_variable
...
```

## Ranged labels
These are a special kind of label that is defined by an address range instead of a single address. Ranged labels will receive an index when used as an operand by some instruction. Additionally, only the first byte of the range will receive a jump label.

# Comment Section
This section can be used to add comments to the disassembly. A comment section is started with the line `comments:`.

Each line of a comment section has the following form:
```
<address-expression> "<comment>" <newline>
```
`<address-expression>` specifies the address at which the comment should appear in the disassembly. It must be a single address and can not be an address range. 

Example:
The following label file
```
comments:
$007f    "Here is my comment"
```
results in the following listing:
```
...
$007f    INR A    ;Here is my comment
...
```

# Examble label file
Here is how one of your label files might look like:
```
include:
"labels_graphics.txt"
"labels_sound.txt"

#------------------

segments:
$0000 .. $00ff	Init
$0100 .. $07ff	dwords	Level_data
$0800 .. $08ff	text	Text_data

#Stored as 2bpp bitmaps
$0900 .. $13ff	dwords	Graphics_data

#------------------

labels:
$2124	move_character
$255a	load_room

$4010	player_hp
player_hp + 2	player_x_coord
player_hp + 4	player_y_coord

#------------------

comments:
$255a	"Room index in register D"
$257f	"Spawn player at loading zone"
```