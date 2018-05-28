# SQuAT Call Graph

## Description
A tool to analyze and visualize the calls of SEFFs in Palladio Component Models. The tool exports dot-files and a corresponding graph for each external call in the usage model. In addition, an overview of the external calls and a text file with general information is provided.

### The Graph
* The start node is the external call in the usage model
* The squares are components
* The circles are the SEFFs - identified by the implemented interface and method
* The dotted circles are not implemented or Start-Stop-SEFFs
* The arrow is a call from one SEFF to another
* The number of calls to one component is attached to the arrow

### What it does not...
* Describe the internal behaviour of a SEFF
* Describe the ordering of the calls
* Handle interfaces with the same name implemented by the same component. This seems to be a problem in the PCM-part of the tool, which identifies the interfaces by name instead of id (?)

## Installation
* Download and install GraphViz
* Checkout the repository
* Use io.github.squat_team.callgraph.main.SQuATCallGraphMain to run the tool from within Eclipse OR use the call graph interface as it is used in this class

## Hints:
* Only tested on Windows 10
* Only tested on PCM 4.0
* External Calls in the usage model should have unique names, otherwise some result files could be overwritten

## Structure:
The tool consists of own code and three other projects. The traversal of the model is performed by the dependency solver of the PCM project. Headless Palladio is used to simulate the Eclipse environment. An API for GraphViz is used to generate the graphs.