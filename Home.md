# Introduction to Atext

Atext is an intuitive, human-readable format for storing any structured data in a universally-compatible text file. Metadata required to interpret the structured data is included in the atext document, making it portable across applications. Atext is easily ingested into an [Amorfs Conceptual Data](https://github.com/amorfs/learn) graph. 

Atext is different from other data formats because it includes, and distinguishes between, underlying information concepts, the relationships between them, and the data expressing them. 

The distinction between a concept and its expressions is illustrated in the example below. The concepts are from https://www.w3.org/TR/turtle/ so Atext and Turtle (RDF graphs) can be easily compared.

```
#spidey 	Spider-Man | Spidey | Peter Parker | Spiderman
```

In the example, a concept for Spider-Man is created, and four text strings are linked to it. Concepts tags begin with a hash (#spidey).  The text strings are all valid expressions for the #spidey concept. The preferred expression is listed first.

More expressions can be added to make data easy to match and avoid duplicates and discrepancies.

```
#spidey <https://en.wikipedia.org/wiki/Spider-Man>
#spidey <https://ru.wikipedia.org/wiki/Человек-паук> {russian}
```

Human and machine-readable expressions are encouraged, especially URIs to universally recognised authorities. In this way, individual concepts in the text become unambiguous. Concepts inside the curly braces after an expression describe data type, language, unit of measure or other relevant facts to aid comprehension.

It is not necessary to declare a concept tag. Any linked expression can be subsequently used to refer to the underlying concept.

The information is structured using RDF-inspired associations between concepts. They are associated in groups of three, the subject, a predicate and an object.  

Atext implements a subset of Amorfs suitable for existing digital data. Incredibly, only two predicates are needed to capture all the common structures in use today, including tables and indexes, parameter-value pairs, and hierarchies. 

Those two predicates, and the symbols that represent them in atext, are:

Symbol | Predicate |		Purpose
:---: | --- | ---
`-` 	| has one or more 	| hierarchy, table/field, file structure  
`[…]` 	| which is/are 		| classification, parameter/value, heading/column

Here is some text to illustrate the predicate symbols in action. In atext, always read the hyphen as “has one or more”, the open square bracket as “which is/are”, the comma as “and” and the vertical pipe (|) as “or”.  

```
Marvel universe 
	- fictional superhero [ Spider-Man, Green Goblin ]
```

The text above can be read as: “The Marvel Universe has one or more fictional superheroes which are Spiderman and Green Goblin”.

When that text is processed, the following concepts are created. 

1.	Marvel universe
2.	fictional superhero
3.	Marvel universe has a fictional superhero
4.	Spider-Man
5.	Marvel universe has a fictional superhero which is Spider-Man
6.	Green Goblin
7.	Marvel universe has a fictional superhero which is Green Goblin

Notice that even the associations (3, 5 and 7) become concepts in their own right. The first association (3) is then used in the later associations (5 and 7). This recursive behaviour enables atext to be very precise about the meaning assigned to any concept, general or specific.

Association concepts can also be assigned to a concept tag and used subsequently. 

```
Marvel universe 
	- fictional superhero (#hero) [ Spider-Man ]

#hero [ Green Goblin ]
```

In the example above, the “Marvel universe has a fictional superhero” concept is assigned to the #hero concept tag.  Atext expects the associated concept tag to be in brackets after the object concept. It can then be used in subsequent associations.

Here is a more comprehensive example to illustrate additional features of atext.

```
This document 
	- language [ english [default], russian #ru ]
	- unit of measure [ ton #tons ]

#tons <https://en.wikipedia.org/wiki/Short_ton>


// Describe the characters in the marvel universe

Fictional Universe [
	Marvel #2	
		- Person #3 [
			Green Goblin #4 (#goblin),
			Spiderman | Человек-паук {#ru} #5 (#spidey)
				- creator (1962-08) [ Stan Lee 1922-2018,
							  Steve Ditko ]
				- max bench press [ 10 {#tons} ]
			]
	]

#2 <https://en.wikipedia.org/wiki/Marvel_Studios>
#3 <http://xmlns.com/foaf/spec/#term_Person> 
#3 <https://en.wikipedia.org/wiki/Person>
#4 <https://en.wikipedia.org/wiki/Green_Goblin>
#5 <https://en.wikipedia.org/wiki/Spider-Man>
#5 <https://ru.wikipedia.org/wiki/Человек-паук> {#ru}


// Describe that green goblin and spiderman are enemies

#goblin -- enemy #6 [ #spidey ]

#6 foe
#6 <http://www.perceive.net/schemas/20031015/relationship/#enemyOf>
#6 <https://en.wikipedia.org/wiki/Enemy>
```

This example introduces many of features of atext: concepts, associations, expressions in human and machine languages, has-a and which-is predicates, constants, concept tags, synonymous expressions for a single concept and reflexive association.

Here is a brief explanation of each line and the corresponding atext features. The rest of this section describes them in more detail.

```
This document 
	- language [ english [default], russian #ru ]
	- unit of measure [ ton #tons ]
```

Information for the parser about how to interpret an atext document is associated with the “This document” concept. 

“This document has a language which is english which is the default.”

Russian language is also mentioned, and assigned to a concept tag for convenience when it is subsequently used in expressions.

A unit of measure is also created and assigned to #tons. 

```
#tons <https://en.wikipedia.org/wiki/Short_ton>
```

To avoid any confusion about the definition of a ton, the concept is explicitly linked to a widely recognised URI with details of the intended meaning.

```
// Describe the characters in the marvel universe

Fictional Universe [
	Marvel #2	
		- Person #3 [
			Green Goblin #4 (#goblin),
			Spiderman | Человек-паук {#ru} #5 (#spidey)
				- creator (1962-08) [ Stan Lee 1922-2018, 
							  Steve Ditko ]
				- max bench press [ 10 {#tons} ]
			]
	]
```

Comments are permitted and begin with double-slash //.

Concept tags are included with expressions like Marvel and Person so they can be linked to URI expressions later on.

The #goblin concept is in brackets because it is assigned to the association that was created between Green Goblin and Marvel. That association, fully expressed, is:

> Fictional Universe which is Marvel has a person which is Green Goblin.

```			…
			Spiderman | Человек-паук {#ru} #5 (#spidey)
				- creator (1962-08) [ Stan Lee 1922-2018, 
							  Steve Ditko ]
				+ max bench press [ 10 {#tons} ]
```

This snippet of text describes the Spider-Man concept in the Marvel Person association.

Spider-Man is expressed in english and russian. The curly braces indicate to the parser that the expression is in russian language. 

What is the difference between the #5 and #spidey concept tags? The #5 tag is Spiderman himself, and is used subsequently to link more expressions for Spiderman. The #spidey tag, in brackets, points to the association that was created between Spiderman and Marvel. That relationship, fully expressed, is:

> Fictional Universe which is Marvel has a person which is Spiderman.

In the context of that relationship, some additional information is provided, namely the creators Stan Lee and Steve Ditko. The “-“ means the association is contextual. The association is:

> …person which is Spiderman has a creator which is Stan Lee

The date in brackets after “creator” locates the association in a timeline. Dates can be moments in time, periods of time, or open ended. Being in brackets, the date applies to the association that was made. Without the brackets, the date applies to the concept, as shown for Stan Lee.

Spiderman’s maximum bench press is shown as 10 tons. The “+” means the association is with Spiderman (#5), not his association to Marvel comics (#spidey). The bench press association is:

> Spiderman has a max bench press which is 10 {#tons}.

The curly brackets contain concepts that aid comprehension of an individual expression. They may describe the data type, language, unit of measure or other relevant facts. The parser is free to use this information to store expressions more efficiently. Browsers use it to select the most useful expression for a particular user or mode of communication. Processors use it to consolidate data from different sources and eliminate redundancy and inaccuracy.

```
// Describe that green goblin and spiderman are enemies

#goblin -- enemy #6 [ #spidey ]

#6 foe
#6 <http://www.perceive.net/schemas/20031015/relationship/#enemyOf>
#6 <https://en.wikipedia.org/wiki/Enemy>
```

Finally, the fictional relationship between Spiderman and Green Goblin is described.

The "--" indicates a reflexive association. If possible the subject is the higher order or most familiar concept. If the subject and object are peers with no useful distinction, then the association goes both ways. 

The reflexive association is exactly the same as describing the associations separately:

```
#goblin - enemy [ #spidey ]
#spidey - enemy [ #goblin ]
```

The meaning of “enemy” is enhanced by adding a synonym (foe) and two well-recognised URIs.
