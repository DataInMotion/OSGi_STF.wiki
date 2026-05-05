# Meeting 2026.05.05
## Participants
* Aurelien Pisu
* James Hunt
* Stefan Bischof
* Jürgen Albert
* Thomas Calmant
* Christoph Rüger
* Peter Kirschner
* Tim Ward

## Notes
* Everyone is to create issues with the enhancements and ideas as sub issues under the workpackages subissues
* Ideas will be discussed and prioritized from meeting to meeting 
* Jürgen will give all participants write priviliges
* James asks what Java language level we will aim for
  * Tim points out that equinox has a strong requirement to stay 1.8 compatible
* Stefan wants to start ASAP with the split and Maven migration of the osgi repo
* Christoph has thoughts on the SBOM stuff and will create an issue
  * James injects, that they want to create SBOM using their runtime
  * James will add his usecases to the issue of Christoph, so we can figure out the best solution
* Stefan asks about JUnit 6
  * We can get contact to the main JUnit Maintainer, to help getting a stable API
* Peter asks about the different build tools and scopes
  * Stefan clarifies, that we currently only talk about the OSGi Specification project and the OSGi Technology projects
    * His goal is, that everything can build on Windows, Linux and MacOS on the console, without any IDE specifics
  * Peter: Maven 4 or latest Maven 3? Stefan: yes
    * Goal is maven 4, but should run on 3 until 4 is released
* Maven 4 migration of the bnd maven plugin is one of the stated goals. Tim and Stefan point out, that the maven 4 release date is still unclear





