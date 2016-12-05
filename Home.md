# Socio-Ecological Enterprises' Dialogue Concept Mapper

Here's some notes about the current state of the dialogue to concept mapper, which was developed as part of a small project with Derby City Council's Local Area Coordination team ([@LACDerby](https://twitter.com/LACderby)).

They were written by [Dave Gerrard](https://github.com/ShakeyDave) on 5th December 2016.

## Road map for technology development

1. **Move to a more open linked data store:** the current prototype uses Neo4J with the .Net Neo4J client. These were chosen purely for speed because I'd built up a bit of experience using those tools during [my PhD] (https://dspace.lboro.ac.uk/dspace-jspui/handle/2134/22350). However, Neo4J is a proprietary tool - free to use at small scale, but pay-for when you scale-up. This doesn't really suit the ethos of Socio-Ecological Enterprises, so moving the graph data store to something like [Titan](http://titan.thinkaurelius.com/) (maybe on top of Cassandra), or some sort of [JSON LD](http://json-ld.org/) store would suit better. 
2. **Port to a more open language:** as per the above, the initial development was undertaken using C# .Net, as that's the language I was most familiar with at the time. I still highly rate C# as a language, but it would be kind of hypocritical to moan about coupling the product to a proprietary database, and still be OK with coupling it to a proprietary OS. So this opens up two possible routes forward: 1 - stick to C# but make sure it works in [Mono](http://www.mono-project.com/), or 2 - port the next version (see below) to a different language (most likely contenders being Python or Java). This decision needs to be taken in line with the outcome of point 1 above - whichever language is chosen needs to be 100% friendly with the graph datastore choice, so if it's Titan / Cassandra, that points towards Java, but JSON LD would likely be a bit more flexible?
3. **Implement V0.2:** Use the PseudoCode listed below, with whichever ports are decided upon for data and language, to implement the next version. This will be a complete re-write of the code as it exists currently, as the core logic described below is a complete change to the V0.1 logic. (Indeed, V0.1 has only been uploaded as a method of documenting how to extract data from [Compendium](http://cognexus.org/download_compendium.htm) XML, as much as anything).
4. **Improve the 'multi-meeting' functionality:** At present, the system doesn't support multiple meetings very well at all. It really is just as rough a proof of concept as it can possibly be. One of the very first things it needs to be able to do is cope better which adding data from more than one meeting, so the concepts that are important to organisations can emerge.

### In the longer term

1. **Move the whole thing to a web interface:** Instead of using Gephi on a desktop, allow real-time analysis across multiple users by using something based upon [Sigma.js](http://sigmajs.org/). In the first instance, this could be achieved by uploading exports of Compendium XML into a shared database, but for even more seamless integration...
2. **Integrate Compendium into the web app:** ... so all the users have to do is run their meetings online from the word go. (Note: our current customers might struggle in some instances as a web connection can't be guaranteed in all locations - so getting here via the upload model described above would allow both options).

## PseudoCode for core V0.2 logic

The pseudocode below was written by Philipp while he built the following [Gephi](https://gephi.org/) graph using data derived from dialogue maps of meetings with Derby City Council's Local Area Coordination team. This was the graph he produced.

![Graph of concepts extracted from dialogue](https://github.com/SocioEcologicalEnterprises/DialogueConceptMapper/blob/Dev/WikiImages/ConceptInGephi.gif)

The graph shows the main concepts extracted from two meetings' worth of dialogue. The key aspect is that the more repeated concepts are central (which will happen naturally to all key concepts), and connected with thicker edges. (We would also like them to have larger nodes and bigger labels - which ought to be easy enough to do...)

1. Open workspace with all concept nodes.
2. Start at first statement. 
