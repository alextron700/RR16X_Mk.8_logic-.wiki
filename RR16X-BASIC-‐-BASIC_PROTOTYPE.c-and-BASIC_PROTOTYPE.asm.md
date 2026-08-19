This is a small basic-esque programming tool. As such, it is intentionally minimalist. 

SUPPORTS:
- Variables
- Arithmetic
- functions
- string literals

## Section 0: Program Structure
Programs are supplied as source text, and consist of statements. Whitespace and newlines are ignored in lexing. Statements must terminate with a ;
EXAMPLE:
```
x = 10;
y = 20;
print x;
print y; 
```

## Section 1: Variables
variables are assigned with:
` name = expression ` 

EXAMPLE: 
```
x = 42;
y = x + 8; 
print y;
```

##Section 2: undefined variables
Using an undefined variable will produce an error.


## Section 3: Numbers
Numeric literals consist of decimal digits: 
` x = 123; `
Currently, negative literals are unsupported.
' x = -123; ` 
instead: ` x = 0 - 123; `

## Section 4: Expressions
the expression grammar is intentionally simplistic. 
an expression consists of: 
` operand `
or
` operand operator operand `
where operand is a number or variable (See Sections 3 and 1)

## Section 5: Supported operators
This set is deliberately minimalist
```
 + Add
- Subtract
* multiply
& BW and
| BW or
= equality
< less than
> greater than
```
Examples:
```
x = a + b;
x = a - b;
x = a * b;
x = a & b;
x = a | b;
```
## Section 6: operator precedence
Currently unsupported or buggy at best. 
parenthesized operations are not supported under the current implemenation

## Section 7: Print
Strings can be printed:
`
print "HELLO";
`
Variables can be printed:
```
x = 42;
print x;
```
The standalone C interpreter prints the numeric value of a numeric variable.

Output is followed by a newline.
## Section 8: If
``` 
if(x) {
 print "TRUE";
}
```
anything != 0 is true
== 0 is false 
else is not supported

## Section 9: WHILE
```
while (x < 5) {
 print x;
 x = x + 1;
} 
```
the condition is evaluated before every iteration. Nested loops are supported.
EXAMPLE:

```
x = 1;

while (x < 3) {
    y = 1;

    while (y < 3) {
        print x;
        print y;
        y = y + 1;
    }

    x = x + 1;
}
```
## SECTION 10: FOR 
the current syntax is: 
```
for variable = start to end {
...
}
```

EXAMPLE:

```
for i = 1 to 5 {
    print i;
}

produces:
1
2
3
4
5
```

## SECTION 11: Functions
Function parameters are unsupported in the current version
declaration: 
```
func hello() {
  print "HELLO";
}
```
call: 
`
hello();
`
functions calling other functions is supported:
```
func second() {
    print "SECOND";
}

func first() {
    print "FIRST";
    second();
    print "BACK";
}

first();
```

recursive calls are allowed. Return values are not supported either. 
## SECTION 12: Scope
The current implementation assumes all variables are global. 

## SECTION 13: Strings
String literals are supported, string variables are not. 
```
print "HELLO";
``` 
## Section 14: Current Limitations

The following are intentionally outside the current language:

- `else`
- Function parameters
- Return values
- Local variables
- String variables
- Negative literals
- Parenthesized expressions
- Operator precedence
