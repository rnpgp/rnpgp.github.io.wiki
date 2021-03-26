This is the proposal for Google's Season of Docs 2021.

Project title: Updating documentation of RNP with Doxygen

# About RNP

RNP (https://www.rnpgp.org) is an open-source, openly-licensed RNP cryptography suite, which aims to facilitate usable end-to-end encryption based on zero-trust. Its high-performance C++ library provides a set of cryptographic primitives compliant with the OpenPGP (RFC 4880) standard. The RNP suite is officially supported and funded by Mozilla and EU’s Horizons 2020 (through NLNet). RNP is used by Mozilla’s Thunderbird to enable end-to-end encryption across its 35+ million users, enabling Thunderbird to be the world’s most popular mail client that supports end-to-end encryption. RNP has undergone heavy security testing by Mozilla and Cure53, with public security reports provided on the Internet.

# Volunteer Mentors

The following individuals of the project community have offered to act as volunteer mentors for this project:

* Daniel Wyatt, Lead Developer of the RNP OpenPGP library, IETF contributor, previously at FEMA, Google Summer of Code participant
* Wong Wai Kit, formerly a professorial staff at the Hang Seng University of Hong Kong in the area of security and cloud, an experienced technical writer in government-funded projects.  

# Project description

## Our Project’s problem

RNP currently provides minimal API documentation as an integrated library, which is insufficient for most developers who need to perform native integration, and inadequate for those who utilize RNP from the command line. Better documentation will aid more pairs of eyes to review and improve adoption of the RNP library, which will help expose problems not yet discovered in RNP. This category of work aims to provide a reference guide for both the library and CLI, and provide a set of guides for easier adoption of the RNP components.

Documentation of codes with on-going development is a headache for development teams. It is very often that existing documentation is outdated and thus not helpful. The development team needs to spare additional efforts to develop documentation for Doxygen is a more scalable way to update the documentation. It parses the sources and generates the documentation automatically. Documentation can be made up-to-date easily and reduces efforts from the development team. This project shall use Doxyygen for developing the documentation to achieve a more efficient documentation routine in the long run.

## Project scope

This project aims to (i) develop up-to-date and more detailed documentation of the project, and (ii) use Doxygen.
To be more specific, the tasks of the technical writer in this project include the following:
* Audit the existing documentation and codes to identify gaps between them
* Work with the project team to develop missing documentation
* Develop/Update the documentation to use Doxygen
* Perform a usability test on the documentation and identify parts that are the most difficult to follow
* Use the result from the usability test to develop more comprehensive documentation for the top prioritized use cases  

# Measuring project’s success
There are two objectives of the project: (i) provide detailed and updated documentation to aid more users to join the project community; and (ii) adopt Doxygen to keep the documentation up-to-date. The first objective can be reflected by the number of (new) users of the project. The second objective is straight-forward to realize. We would consider the project successful if, after publication of the new documentation
* The number of users of the project increases by 10%; and
* The documentation can be generated automatically using Doxygen.

# Budget

|Item|Amount|Running Total|Notes/justifications|
|---|---|---|---|
|Technical writer|4,800.00|4,800.00||
|Swag|200|5,000.00|Project T-shirts (with shipping)|
 
# Additional information
We have no experience in Google Seasons of Docs but some project team members are experienced technical writers. We know how we can work with the appointed technical writer to develop the desired documentation.