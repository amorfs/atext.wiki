Some discrete concepts can only be expressed in terms of other concepts. Addresses are a good example. An address is a concept, comprising a house number, street, suburb, city, state or province and country. For this reason concept term is optional with the has-a construct.

This example creates an address concept but links no expression directly.

```
Address [ + box [1234] + city [Melbourne] + postcode [3000]]
```

> Concept C1 links to expression Address  
> Concept C2 links to expression which-is  
> Concept C3   
> Concept C4 associates concepts C1,C2,C3  
> Concept C5 links to expression has-a  
> Concept C6 links to expression box  
> Concept C7 associates concepts C4,C5,C6  
> Concept C8 links to expression 123  
> Concept C9 associates concepts C7,C2,C8  
> etc

Concept C3 is the address concept and it has no expression linked directly. To refer to the address later it can be assigned to a tag, as follows:

```
Address [ #addr1 + box [1234] + city [Melbourne] + postcode [3000]]
```

The address can be included in future associations as #addr1.