# Learn X in Y minutes, Where X=Dao

```Nim
# A number sign starts a one-line comment;

#{
    Adding a pair of { and a } makes it a multi-line comment;
#}

###################################################################
## Constant, Variable, Invariable and Type Alias Declaration;
###################################################################
const maxCount = 512        # Constant with initialization value;
var count = 128             # Variable with implicit integer type;
var text: string = "Hello"  # Variable with explicit string type;
invar message = text        # Invariable (immutable with the scope);
type MyStringType = string  # Type aliasing;

###################################################################
## Numbers:
###################################################################
var bnum1: bool    = true    # Boolean number with true value;
var bnum2: bool    = false   # Boolean number with false value;
var inum1: int     = 123     # Integer number;
var inum2: int     = 0x12d   # Integer in hexadecimal format;
var fnum1: float   = 123.45  # Floating pointer number;
var fnum2: float   = 12E-3   # Float in scientific format;
var cnum1: complex = 123C    # Complex number;
var cnum2: complex = 12.3C   # Complex number;

###################################################################
## Strings:
###################################################################
var astring  = "Hello"
var verbatim = @[]Verbatim text@[]
var html_source =
@[html:123456]
<body>
<span name="test"></span>
</body>
@[html:123456]
# Verbatim text can be included in Dao source code with
# a pair of special quotation strings "@[delimiter]".
# As long as "delimiter" does not appear in the text body,
# any character can be used in the text.

###################################################################
## Enum Symbols
###################################################################
# "enum" is a type that defines a set of symbols with associated
# integer values. It can be used to represent states and flags.

# State enum uses comma to separate entries:
enum Direction
{
    East,
    West,
    South,
    North,
}
var dir1: Direction = Direction::East
var dir2: Direction = $East
# The above two are equivalent. But the second one uses enum symbol
# which is more convenient in many cases. Enum symbol is defined by
# prefixing an identifier with a dollar sign. Its interpretation is
# determined by the target enum types. In this case, the target type
# is "Direction", so "$East" will be interpreted as "Direction::East".

# Flag enum uses semi-colon to separate entries:
enum RectSide
{
    East;
    West;
    South;
    North;
}
var freeSides = $East + $West        # Flag enums are combinable;
var freeSouth = $South in freeSides  # Flag checking;

# Direction and RectSide can also be defined as:
type Direction2 = enum<East,West,South,North>
type RectSide2  = enum<East;West;South;North>



```