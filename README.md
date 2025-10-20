# Black Myth: Wukong - Neo4j Knowledge Graph Example

## 1. Overview

This project provides a practical example of building and querying a knowledge graph using the Neo4j graph database. It utilizes characters, weapons, skills, and locations inspired by the game "Black Myth: Wukong" to demonstrate how graph databases can model and explore complex relationships within a game world.

The primary goal is educational, showcasing:
* Graph data modeling concepts (nodes, relationships, properties).
* Importing data into Neo4j from CSV files.
* Writing Cypher queries to build and interrogate the graph.

## 2. Features

* **Defined Data Model:** Clear definition of node labels (`Character`, `Weapon`, `Skill`, `Location`) and relationship types (`HAS_WEAPON`, `HAS_SKILL`, `LOCATED_IN`) relevant to the game context.
* **Sample Dataset:** Small but illustrative dataset provided in CSV format, ready for import.
* **Database Build Script:** A `build_monkey.cypher` script automates the creation of constraints, indexes, nodes, and relationships from the CSV data.
* **Example Query Script:** A `sample_monkey.cypher` script provides various Cypher queries to demonstrate how to retrieve and analyze information from the graph.

## 3. Data Model

The knowledge graph consists of the following components:

### Node Labels:

* `:Character`
    * Properties: `id`, `active`, `effectiveTime`, `moduleId`, `FSN` (Full Specified Name, e.g., '孙悟空'), `history`, `nodetype` ('character')
* `:Weapon`
    * Properties: `id`, `active`, `effectiveTime`, `moduleId`, `FSN` (e.g., '如意金箍棒'), `history`, `nodetype` ('weapon')
* `:Skill`
    * Properties: `id`, `active`, `effectiveTime`, `moduleId`, `FSN` (e.g., '七十二变'), `history`, `nodetype` ('skill')
* `:Location`
    * Properties: `id`, `active`, `effectiveTime`, `moduleId`, `FSN` (e.g., '花果山'), `history`, `nodetype` ('location')

### Relationship Types:

* `(:Character)-[:HAS_WEAPON]->(:Weapon)`
    * Properties: `id`, `active`, `effectiveTime`, `moduleId`, `characteristicTypeId`, `modifierId`, `history`, `rolegroup`
* `(:Character)-[:HAS_SKILL]->(:Skill)`
    * Properties: `id`, `active`, `effectiveTime`, `moduleId`, `characteristicTypeId`, `modifierId`, `history`, `rolegroup`
* `(:Character)-[:LOCATED_IN]->(:Location)`
    * Properties: `id`, `active`, `effectiveTime`, `moduleId`, `characteristicTypeId`, `modifierId`, `history`, `rolegroup`

## 4. Project Structure