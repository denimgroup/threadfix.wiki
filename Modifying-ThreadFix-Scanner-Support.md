This page describes the process of adding to scanner support in ThreadFix.

## Why?

There are two main use cases for editing the ThreadFix scanner plugin. The first is adding new scanner support. For this you will need to write a parser, include mappings from the scanner's vulnerability types to CWE types, and add scan file recognition support. The second use case is updating existing scanner support, either to fix bugs or support a new version.

## First Steps

There are a few things you need to do before you can start to write or edit scanner support.

* Set up a development environment as described [here](Environment-Setup). 
* Obtain a scanner file with the required information: type, path, and parameter for dynamic scans, and type, file, and data flow elements for static scans. Most ThreadFix importers use the XML format because most scanners support the XML format. 

## Data Format

[This page](Vulnerability-Format) may help to understand the relationships between ThreadFix domain objects.

## Writing an Importer

The actual parsing code lives in an AbstractChannelImporter subclass. 

## Updating mappings

The mappings are all contained in the folder threadfix-importers/src/main/resources/mappings. The directory is full of CSV files with mapping information.