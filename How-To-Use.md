## Contents

1. <a href="#config">Configuration</a>
1. <a href="#rules">Rules</a>

<a name="config" />

## Configuration

### Checking

Values ​​intended for checking entities:

#### Type

How the entities should be checked?

| Name | Description |
| --- | --- |
| `EVENT` | Checks when a new entity spawns (CreatureSpawnEvent) |
| `INTERVAL` | Checks for all entities in the rule world every x interval |

#### Interval

Every how often we should check entities?, this is in seconds and is only used if the checking type is `INTERVAL`.

<a name="rules" />

## Rules

Rules are used when analyzing an entity to determine a exceed of entities, it is a set of instructions as the radius in which we will search entities for, etc. 

To create a new rule, simply create a new YAML file and put it in the plugin `rules` folder as the file will be empty, when the plugin starts again, the plugin will modify that file and add the missing attributes, however when the rules folder is created for the first time a default rule will be created to speed up the process.

<a name="rules_attributes" />

### Rule Attributes

By default a rule has the following values:

#### allowedEntities

What type of entities we will check for?

#### allowedWorlds

In what worlds this rule will be enabled on, if when checking an entity the entity location world is not present in this list, the entity will be not checked, having this to empty can check in all worlds.

#### radius

In what radius will we look for the entities?, note that a single entity in this radius will be analyzed first, but if another entity is found in this radius then more will be analyzed from this radius and entity location, then it is like the radius will expand as we do it 'recursively'.

#### maxAmount

What is the maximum number of entities that we can have in the area?

#### options

The exclusions that we can add to the entities, such as if it is tamed or more, this is better explained in the  <a href="#options">Options</a> section.

<a name="options" />

## Options

Extra values ​​that can be enabled for extra functionality when checking entities, i.e checking if an entity has a name, is tamed or more, by default the plugin incorporates the folowing options that users can use:

| Option Name | Type | Description |
| --- | --- | --- |
| `tamed` | Boolean | Checks if the entity is tamed |
| `named` | Boolean | Checks if the entity has a name |


