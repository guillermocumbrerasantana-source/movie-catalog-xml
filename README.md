# Movie Catalog XML Project

## Project Title
Movie Catalog XML Project

## Description
This repository contains a simple XML document (`movies.xml`) and a DTD file (`movies.dtd`) that defines and validates the structure of a small movie catalog. The XML document is well-formed and valid according to its DTD.

## Getting Started

Clone this repository:
```bash
git clone https://github.com/guillermocumbrerasantana-source/movie-catalog-xml.git
cd movie-catalog-xml
```

Or download and extract the provided ZIP file.

Make sure both `movies.xml` and `movies.dtd` are located in the same directory.

### Validate locally with xmllint (Linux / macOS with libxml2 installed)
Check well-formedness:
```bash
xmllint --noout movies.xml
```
Validate against the DTD:
```bash
xmllint --noout --dtdvalid movies.dtd movies.xml
```

If you prefer a GUI, use an XML editor (e.g., XML Notepad, oXygen) or an online validator.

## Acknowledgment
- https://github.com/PurpleBooth/a-good-readme-template
- https://www.w3schools.com/xml/
- https://www.tutorialspoint.com/xml/xml_dtds.htm

## Authors
- Guillermo Cumbrera Santana

## Template used
Based on PurpleBooth's "a-good-readme-template".
