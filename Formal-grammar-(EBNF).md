This page describes the formal grammar for a well-formed atext document. It used a simple Extended Backus-Naur Form (EBNF) notation, defined in [XML 1.0 EBNF-NOTATION](https://www.w3.org/TR/xml/#sec-notation).

```
[ 1] structextDoc	::= statement *
[ 2] statement	        ::= baseConceptTerm 
[ 3] baseConceptTerm    ::= concept (hasa conceptTerm?)* (whichis conceptTerm (',' conceptTerm)* whichisEnd)?
[ 4] conceptTerm	::= concept ('('TAG')')? (hasa conceptTerm?)* (whichis conceptTerm (',' conceptTerm)* whichisEnd)?
[ 5] hasa		::= '-' | '--' | '+' | '++'
[ 6] whichis  	        ::= '['
[ 7] whichisEnd 	::= ']'
[ 8] concept		::= (expressionTerm (‘|’ expressionTerm)*)? TAG?
[ 9] expressionTerm	::= (expression ('{'concept’}’)?)
[10] expression	        ::= TextLiteral | NumericLiteral | BooleanLiteral | MIME

[11] TAG 		::= '#'[a-zA-Z0-9]+ ('-' [a-zA-Z0-9]+)*
```