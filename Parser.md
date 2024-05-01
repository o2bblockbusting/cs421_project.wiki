# What does the parser do?
The parser converts a list of sequential tokens into a tree of expressions that can be easily understood and executed by an interpreter. There are different types of expressions like conditionals, loops, literal, variables, etc. that represent different parts of the program structure. The parsing stage is also where any syntax errors are caught and displayed to the user. The parser is written in Java like the rest of the program with no external dependencies.

## Grammar
program        → block

block          → statement+

statement      → assignment | while | if | function_call | print | array_func_call | return | break | continue | quit

assignment	   → ("A" IDENTIFIER TYPE ("[]")? "V" comparison1) | function_def

function_def   → "A" IDENTIFIER "F" TYPE? "V(" (TYPE IDENTIFIER)? ("," TYPE IDENTIFIER)* ")Y" block "Z"

while          → "W" comparison1 "Y" block "Z"

if             → "I" comparison1 "Y" block "Z" ("E" (if | "Y" block "Z"))?

function_call  → IDENTIFIER "(" (comparison1)? ("," comparison1)* ")"

array_func_call→ IDENTIFIER "~" IDENTIFIER "(" (comparison1)? ("," comparison1)* ")"

print          → "P(" (comparison1)? ("," comparison1)* ")"

return         → "R" comparison1

break          → "J"

continue       → "K"

quit           → "Q"



comparison1    → comparison2 ( "|" comparison2 )*

comparison2    → comparison3 ( "&" comparison3 )*

comparison3    → term ( ( "<" | ">" | "<=" | ">="  | "=" | "!=" ) term )*

term           → factor ( ( "-" | "+" ) factor )* ;

factor         → unary ( ( "/" | "*" | "%") unary )* ;

unary          → ("-" | "+" | "!") unary | primary ;

primary        → NUMBER | IDENTIFIER | function_call | array_func_call | "( cast_type )" | "(" expression ")" ;





TYPE is Long L, Int N, Double D, Float G, String S, Char C, Bool B