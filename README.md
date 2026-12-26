# Catalogue

The Catalogue is a rich index of files and file content.

The Catalogue is an [OpenSkills project](https://www.openskills.org/projects/catalogue/).

## Purpose

The aim of the Catalogue is to build and maintain a catalogue
of file system accessible content across all reachable storage
media and data sources, independently of storage technology,
operating system and physical location.

The Catalogue should enable us to answer questions such as:

- Where can I find copies of the content of this file?
- How many copies of this content are there?
- What content is unique to a particular storage medium?
- What has changed since a previous crawl?
- Do different files contain the same image?
- What documents contain a particular piece of text?

## Approach

The Catalogue distinguishes between immutable binary content
(blobs), the names by which content and other items are known,
and the observations made about those names over time.

The gathering of information is divided into two complementary
activities:

- Crawling: navigating data sources and recording sightings.
- Analysis: establishing the properties of blobs and discovering
  relationships between them.

Both activities may be performed incrementally by software
components with differing capabilities.

## Principles

- Independence from particular storage technologies.
- Independence of content identity from name and location.
- Preservation of historical observations and their provenance.
- Support for incomplete observations and inaccessible content.
- Extensibility through additional crawlers and analysers.
- Non-destructive operation on source data.
- No operational dependency on external services.

## Implementation

The initial implementation is envisaged to use Python and
PostgreSQL. The software should be capable of operating
across multiple hosts on a local network.

## Documentation

- [Conceptual model](MODEL.md)
- [Guidance for coding agents](AGENTS.md)

## Copyright and licensing

Copyright © 2026 Bruce Badger

The Catalogue software is licensed under the GNU Affero General
Public License, version 3 or later (`AGPL-3.0-or-later`).
See [LICENSE](LICENSE).

The documentation, including the conceptual model and interface
specifications, is licensed under the Creative Commons
Attribution-ShareAlike 4.0 International licence (`CC-BY-SA-4.0`).
See [LICENSE-DOCUMENTATION](LICENSE-DOCUMENTATION).
