# Socio-Ecological Enterprises' Dialogue Concept Mapper

Here's some notes about the current state of the dialogue to concept mapper, which was developed as part of a small project with Derby City Council's Local Area Coordination team ([@LACDerby](https://twitter.com/LACderby)).

They were written by [Dave Gerrard](https://github.com/ShakeyDave) on 5th December 2016.

## Road map for technology development

1. **Move to a more open linked data store:** the current prototype uses Neo4J with the .Net Neo4J client. These were chosen purely for speed because I'd built up a bit of experience using those tools during [my PhD] (https://dspace.lboro.ac.uk/dspace-jspui/handle/2134/22350). However, Neo4J is a proprietary tool - free to use at small scale, but pay-for when you scale-up. This doesn't really suit the ethos of Socio-Ecological Enterprises, so moving the graph data store to something like [Titan](http://titan.thinkaurelius.com/) (maybe on top of Cassandra), or some sort of [JSON LD](http://json-ld.org/) store would suit better. 
2. **Port to a more open language:** as per the above, the initial development was undertaken using C# .Net, as that's the language I was most familiar with at the time. I still highly rate C# as a language, but it would be kind of hypocritical to moan about coupling the product to a proprietary database, and still be OK with coupling it to a proprietary OS. So this opens up two possible routes forward: 1 - stick to C# but make sure it works in [Mono](http://www.mono-project.com/), or port the next version (see below) to a different language. This decision needs to be taken in line with the outcome of point 1 above - whichever language is chosen needs to be 100% friendly with the graph datastore choice.

## PseudoCode for core V0.2 logic