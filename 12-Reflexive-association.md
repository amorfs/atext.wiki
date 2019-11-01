A general principle is associate higher order concepts to lower order concepts when the hierarchy is established. The has-a predicate should associate the parent concept as the subject and the child concept as the object. The hierarchy can be based on subjective factors like which concept is best known to the observer, or most relevant.

In cases where the two concepts are peers and introducing a hierarchy would be confusing, two associations can be created, one going each way. This is a reflexive association.

A reflexive association matches a double has-a syntax and operates on both inherent and contextual associations.

```
Green Goblin -- enemy [ Spiderman ]
```

This is equivalent to two regular has-a associations.

```
Green Goblin - enemy [ Spiderman ]
Spiderman - enemy [ Green Goblin ]
```

Tags for reflexive associations are called aggregated tags, because they reference both associations. 

```
Green Goblin -- enemy [ Spiderman #foes ]
#foes - battle [ In the Grip of the Goblin ]
```

In this example the #foes tag is assigned to two associations, Green Goblin has Spiderman as an enemy, and Spiderman has Green Goblin as an enemy.

The battle “In the Grip of the Goblin” is therefore associated with both #foes associations.

Aggregated tags cascade. In this example, the battle association is also assigned a tag. Since #foes is aggregated, the #battle tag will be as well as an association was created for each foe. When #battle is used to associate the source comic book, respecting the natural hierarchy, an association is created for each of the #battle associations.  

```
Green Goblin -- enemy [ Spiderman #foes ]
#foes - battle [ In the Grip of the Goblin #battle]
Comic book [ Amazing Spider Man - Vol [ 1 - Pages [ 96-98 - battle [#battle]]]] 
```