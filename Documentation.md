# Language Reference
**work in progress**

## Identifiers
We use identifiers for naming of L-scripts, L-systems, module parameters and arguments, variables
and functions. Identifiers are case-senstive. There is couple more rules for naming:

* first character must be letter or underscore (_)
* dollar ($) is first character for variables 
* the other characters should be letters, numbers or underscores.

Examples:
	
    $_variable1, $VARIABLE1, $variable1, Id3nt1f13r

## Comments
L2 language supports inline comments. All characters after `||` are ignored. See example below.

    // this is comment

## Keywords
Below are reserved keywords that cannot be used as identifiers:

* `lscript`
* `lsystem`
* `alphabet`
* `using`
* `sublsystem`
* `call`
* `main`
* `derive`
* `include`

## Data Types
We use just one data type. Variables and arguments can be only real values.

## Statements
Every statement must end with semicolon including declaration of L-system, L-script or alphabet.

    lsystem MyLSystem(A(1), 3) using Turtle2D {
        $a=3;
        // body
    };
    main call MyLSystem();
  
## Operators and Expressions

For assignment we use `=`. It assign value on the right side to the variable on the left side.

Next L2 language supports operators for mathematic formulas:

* additive operators `+`, `-`,
* multiplicative operators `*`, `/`.

Additionally we can use `(`, `)` for changing of priority. See example below:

    $a = $r * ($r + 1);

Special operators for production rules (`-->`, `-h>`) are described next in documentation below.

## Functions
In L2 language for working with colors and mathematic expressions we currently support in-built global functions. 
Identifiers of global functions always start with double underscore `__`.

### __rgb

   __rgb($r, $g, $b, $a)

$r, $g, $b  for red, green, blue channels within interval [0,255]
$a is alpha channel - 0 for tranparent color, 255 for totally visible color

Output is the number within interval [0, 1].

### __hsv

   __hsv($h, $s, $v, $a)

Same as `__rgb` but $h, $s, $v references for the channels of HSV color model.

### __xC
Function is used for scalar multiplication of color (represented by __rgb or __hsv). For example:

    __xC(255, __rgb(1, 1, 1, 1))

is equivalent for the visible white color.

### __XC
Function multiplies two colors (represented by __rgb or __hsv) channel by chanel. For example result of:

    __XC(__rgb(255, 255, 1, 0), __rgb(1, 1, 255, 255))

is transparent black color.

### __random
Function returns random value within interval [0;1).

### __pow

    __pow($base, $power)

Returns $base raised to the $power exponent.

## Modules
We are supporting two kinds of modules:
* modules with parameters,
* modules with arguments.

First kind of modules is usually used on the left side of the production operator (--> of -h>):

    F

or

    F(a, b, c)

We don't use `$` for the paramater identifiers.

Second type of modules is usually used on the right side of the production operator or in axiom definition:

    F

or

    F($a, $b - 3, $a + $b)

We use argument identifiers and variables with `$` respectively.

Rules for the syntax of modules:
* list of arguments or parameters is optional,
* mathemetacial expressions and parameters are separated by comma,
* parenthesis are optional for modules without parameters or arguments.

## Strings

Modules with arguments or arguments within expressions are ofter used for definition of string of modules (shortly just string).
Modules must be separated with space if the first modules don't use parenthesis.
First and second string from example below are equivalent to each other:

    F($a/2) L($angle) F($a/2) R($angle) R($angle) F($a/2) L($angle) F($a/2);

    F($a/2)L($angle)F($a/2)R($angle)R($angle) F($a/2)L($angle)F($a/2);

    F L F()R()R F()L F; 

## Bracket symbols
Strings can contain special bracket symbols for the push/pop state of turtle from the buffer.
We use common used bracket symbols `[` a `]`. L2 validate strings so the number of [ and ] should be the same within the production rule, for example the string below is not valid:

     F($a/2)][ L($angle) F($a/2);

## Sub-L-systems
Strings can contain special symbols that are replaced by the result of calling another sub-L-system.
Currently there are two ways of doing it. 

### sublsystem

Fistly we can use the `sublsystem` statement. Statement is calling derivation of sub-L-system stated after. See:

    I [ sublsystem MyLSystem(B, 1)] A;

In example is called one derivation of L-system `MyLSystem` with axiom `B`. Each iteration of main L-system other two derivation of sub-L-system are made. 
// TODO: example

To use default axiom must state nothing, see:

    sublsystem MyLSystem(, 2);

### call

Second of way of calling sub-L-system within production rule is using `call` statement:

    I [ call MyLSystem(B, 1)] A;

In contrast with `sublsystem` the result of sub-L-system derivation is used as part of the original production string. Result is replacing the place of `call`. During next iteration the productions of the parent L-systems are made instead of the rules of sub-L-system.
// TODO: example

## Alphabet
_Work in progress._

## L-syste
L-systems is the basic unit of the language, see:

    lsystem MyLSystem([axiom], [iterationNumber]) using AlphabetId {
       // body
    };

Keyword `lsystem` is followed by its identifier. Within parenthesis there are two parameters. First is string representing the axiom of L-system. Second is the number of iteration done by complete derivaton.
After `using` keyword is identifier of alphabet. The the block of definition of L-system is border by the curly brackets.
The L-system definition block or simply body of L-system can contain rewriting rules and local variables.

## Rewriting rules

### Schematic and Interpretation rules
Se support both classical production rule (_schematic_) and interpretation rules.
Interpreation rules differs from schemantic by the time of applying them. Schemantic ones are applyied every iteration of derivation, interpretation ones are applyed only on the end of last iteration.

To define schementic rule of L-system we need to use `-->` operator. See:

[ancestor] --> [successor];

For interpretaion rules we need to use `-h>` operator. Except the operator the syntax for both kinds of productions is identical.

See example of L-system for derivating of Koch Flake.

    lsystem KochFlake(F(1) R R F(1) R R F(1), 3) using Turtle2D {
        $_step = 0.1;
        $_stroke = 0.005;
        $_color = __rgb(0,0,0,255);
        $_angle = 60;
        F(a) --> F($a / 2) L F($a / 2) R R F($a / 2) L F($a / 2);
        F(a) -h> F($_step * $a, $_stroke, $_color);
        L -h> L($_angle);
        R -h> R($_angle);
    };

# Stochastic rules
For the one symbol can be defined more than one production. In that case we can determine the probability of applying them. See syntax:

    [productionString1]: [probability1] | [productionString2]: [probability2] | …

There are two ways of defining the different rules for the same ancestor:
* determine rules explicitly,
* using of `|`.

We can combined them, see:

    A(a) --> B($a/2) : 5 | C($a/3);

and

    A(a) --> B($a/2) : 5; 
    A(a) --> C($a/3);

Both examples are equivalent. Module A(a) have the 5 times higher chance of appling the first rule than the second.

## L-script
L-scripts are use for logical encapsulation of L-systems. That L-systems can be called by each other with above mentioned statements `call` or `sublsystem`. See syntax:

    lscript MyLScript {
        // body
        // variables, l-systems
        // marking of the main call
        main call MyMainLSystem();
    };

Keyword `lscript` is followed by identifier and block of the L-script (body) bordered by the curly brackets. Body of L-system can contain declaration of variables, definition of L-systems and must contain the determination of main L-system. For that we use `main` keyword followed by `call` or `sublsytem` and name of L-system. Additionaly we can determine axiom and number of iterations.

## Launching of derivation
Start of derivation is done by the `derive` keyword, see:

    derive MyLSystem;

Keyword `derive` can be used only withing main scope of program.


## Kontext proměnných
Jazyk L2 je jazyk s lexikálním určením doby platnosti proměnných, stejně jako jazyk C nebo JavaScript. Takové jazyky se vyznačují tím, že proměnné patří do lexikálního kontextu programu. Nový kontext je tvořen každým blokem kódu (značeným složenými závorkami) a následníkem v přepisovacích pravidlech. Rozdíl od ostatních jazyků s lexikálním určením doby platnosti spočívá ovšem v tom, že není možné modifikovat proměnnou, která patří do nadřazeného kontextu. Pokud překladač identifikuje počátek nového bloku, pak do jeho kontextu zkopírován kontext nadřazený a nový kontext pracuje pouze s touto kopií.

## Including scripts
For the including one script to another. It is done by the `include` statement, see:

    include 'název_souboru';

# Alphabets

## Turtle2D
2D Turtle Interpretation.
    
    /* Forward while drawing line*/
    F($step, $stroke, $color)
    /* Forward by $step without drawing */
    f($step)
    /* Change turtle direction by $angle to the left */
    L($angle)
    /* Change turtle directio by $angle to the right */
    R($angle)
    /* Push turtle state to the stack */
    [
    /* Replace turlte state by the state on the of the stack */
    ]
    /* 
     * Marks beginning of the drawing polygon filled in with $fillColor, 
     * border by $strokeSize line colored by $strokeColor 
     */
    PU($fillColor, $strokeSize, $strokeColor)
    /* Marks end of the polygon /*
    PS
    /* Marks the vertex of polygon */
    V

# Examples

## KochFlakeScript 

    lscript KochFlakeScript {
        alphabet Turtle2D {
            F, L, R
        };
        
        $scale = 1;
        lsystem KochFlake(F(1) R R F(1) R R F(1), 3) using Turtle2D {
            $_step = 0.1 * $scale;
            $_stroke = 0.005 * $scale;
            $_color = __rgb(0,0,0,255);
            $_angle = 60;
            F(a) --> 
                F($a / 2) L F($a / 2) R 
                R F($a / 2) L F($a / 2);
            F(a) -h> F($_step * $a, $_stroke,  $_color);
            L -h> L($_angle);
            R -h> R($_angle);
        };
        main call KochFlake();
    };
    derive KochFlakeScript;
