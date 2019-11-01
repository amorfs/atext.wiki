This page describes the formal grammar for a well-formed atext document. It used a simple Extended Backus-Naur Form (EBNF) notation, defined in [XML 1.0 EBNF-NOTATION](https://www.w3.org/TR/xml/#sec-notation).

```
[  ] structextDoc	::= statement *
[  ] statement	        ::= baseConceptTerm 
[  ] baseConceptTerm    ::= concept (hasa conceptTerm?)* (whichis conceptTerm (',' conceptTerm)* whichisEnd)?
[  ] conceptTerm	::= concept ('('TAG')')? (hasa conceptTerm?)* (whichis conceptTerm (',' conceptTerm)* whichisEnd)?
[  ] hasa		::= '-' | '--' | '+' | '++'
[  ] whichis  	        ::= '['
[  ] whichisEnd 	::= ']'
[  ] concept		::= (expressionTerm (‘|’ expressionTerm)*)? TAG?
[  ] expressionTerm	::= (expression ('{'concept’}’)?)
[  ] expression	        ::= TextLiteral | NumericLiteral | BooleanLiteral | MIME

[  ] TAG 		::= '#'[a-zA-Z0-9]+ ('-' [a-zA-Z0-9]+)*
```