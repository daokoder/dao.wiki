# Learn X in Y minutes, Where X=Dao

```Nim

# Learn X in Y minutes, Where X=Dao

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
invar message = text        # Invariable (immutable within the scope);
type MyStringType = string  # Type aliasing;

io.writeln( maxCount, count, text, message, MyStringType )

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

bnum1 = bnum1 and bnum2;
inum1 += inum2 % 128;  # Modulo;
fnum1 -= fnum2 * inum1;
cnum1 += cnum2 / fnum2;

io.writeln( bnum1, inum1, fnum1, cnum1 )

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
# As long as "@[delimiter]" does not appear in the text body,
# any character can be used in the text.

io.writeln( astring + verbatim )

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

io.writeln( dir1, freeSides, freeSouth, Direction2.East, RectSide2.East )

###################################################################
## Numeric Arrays
###################################################################
var vec1 = [1, 2, 3]    # array<int> vector (1x3 matrix);
var vec2 = [1.0; 2; 3]  # array<float> transposed vector (3x1 matrix);

var mat1 = [1.0, 2; 3, 4]         # array<float> 2x2 matrix;
var mat2 = [ [1, 2], [3, 4] ]     # 2x2 matrix
var mat3 = array{ 1.0, 2; 3, 4 }  # 2x2 matrix

mat2[0,:] += vec1[:2]  # Add vector to the first row (element-wise);
mat3 += mat1 * mat2    # Element-wise operations;
mat3 /= 5.0

io.writeln( vec1 )
io.writeln( vec2 )
io.writeln( mat1 )
io.writeln( mat2 )
io.writeln( mat3 )

###################################################################
## Lists
###################################################################
var list1 = { 1, 2, 3 }        # list<int>
var list2 = { 1.0, 2, 3 }      # list<float>
var list3 = { 1 : 1 : 5 }      # list<int>: { 1, 2, 3, 4, 5 }
var list4 = list{ 1 : 2 : 3 }  # list<int>: { 1, 3, 5 }

list4.append( 100 )
list4.push( 101, $front )
list4.push( 102, $back )

io.writeln( list1, list2 )
io.writeln( list3, list4 )
io.writeln( "Number of items:", %list4 )

###################################################################
## Maps
###################################################################
# A map with ordered keys can be created using "=>":
var map1 = { => }
var map2 = { "EE" => 5, "BB" => 2, "CC" => 3, "AA" => 1 } 

# A hash map with unordered keys can be created using "->":
var hash1 = { -> }
var hash2 = { "EE" -> 5, "BB" -> 2, "CC" -> 3, "AA" -> 1 }

# Alternative ways to enumerate maps and hash maps:
var map3  = map{ "ABC" => 123, "DEF" => 456 }
var hash3 = map{ "ABC" -> 123, "DEF" -> 456 }

# With explicit type, the initializing float keys are
# converted to integers automatically:
var map4: map<int,string> = { 12.3 => "abc", 45.6 => "def" }

io.writeln( %map1, %hash2, hash3, map4 )

# Get value by key:
var mapValue1 = map2["AA"]
var mapValue2 = hash2["BB"]

# Set value by key:
hash2["CC"] = 33
io.writeln( mapValue1, mapValue2, hash2 )



```