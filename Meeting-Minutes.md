# Meeting 2026.12.08
## Participants
* Jürgen Albert
* Tim Ward
* Peter Kirschner
* James Hunt

## Notes
* General Discussion about moving the bndtools project to Eclipse. Jürgen will kick of the discussion with the Eclipse Foundation.


# Meeting 2026.12.01
## Participants
* Jürgen Albert
* Tim Ward
* Peter Kirschner
* Christoph Rüger
* James Hunt

## Notes
* Tim: First round of Releases is done
* Peter Kirschner: VSCode Plugin for bndtools available now!
* Peter will take a look the maven4, gradle10 and bnd-resolver-maven-plugin issue
* James: asks for feedback for the ServiceLoader implementation and wants to start on the 


# Meeting 2026.11.24
## Participants
* Jürgen Albert
* Guido Grune
* Tim Ward
* James Hunt
* Stefan Bischof

## Notes
* Stefan: Close to release and only minor changes. Some more issues have been identified in various projects and will be addressed.
* Christoph Läubrich asked for funding for improvement on the resolver. We have granted 5 Days for his work.
* Mark started taking care of the Feature Launcher now.


# Meeting 2026.10.27
## Participants
* Jürgen Albert
* Guido Grune
* Tim Ward
* James Hunt
* Stefan Bischof
* Peter Kirschner
* Christoph Rüger

## Notes
* Stefan: Migration is mostly done. The only thing missing is the OSGI CMPN for the Jar and Spec. Link integrity needs to be checked afterwards.
  * Release cascade can start soon: Start with workflow release, then Parent POM and then Typed Event.
  * Tim: RC for Typed Event in the next few days.
  * James: Asks Tim if he saw the PR for the Aries implementation
  * Discussion between Tim and Stefan about the Release and what needs to happen when.
  * 2 More Steps to go: 
     1. Felix does not pass the Framework TCK. 
     2. Bug in the Filter implementation.
* Budgedwise, we reached half way point
* James asks for feedback on the Serviceloader implementation
  * Peter: tested it already and it was working
  * Stefan wants to look at it after the he is done
  * Christoph asks for an example to, so he knows how to test it.




# Meeting 2026.09.29
## Participants
* Jürgen Albert
* Guido Grune
* Tim Ward
* James Hunt
* Stefan Bischof

## Notes
* Some Billing Topics
* Aicas (Kun Feng) collects the new requirements
* Tim and Stefan have close to half of the new OSGi Repos reviewed.
  * Typed Event close to Release
  * Release Train: Parent Pom, OSGi-Test, Core and the then Typed Event

# Meeting 2026.09.22
## Participants
* Jürgen Albert
* Guido Grune
* Tim Ward
* James Hunt
* Stefan Bischof
* Christoph Rüger
* Peter Kirschner

## Notes
* Stefan: OSGi Repo split already done. Changes require approval of Eclipse Foundation, as history committers have no ECA.
* James askes after the the Meeting around the ServiceLoader. Meeting was last Wednesday, but he did not get an invite.
* Tim: Typed Event Spec. What needs to be done, so the new Spec can be released. Stefan points to his initial statement. Should be doable after the Eclipse Approval.
* James: Still looking for Input for the Security Manager Replacement. Stefan points to the Hook, already in discussion for the ServiceLoader. James has concerns.
* Jürgen: Congrats, that he made it past BJ. BJ gave good Input and Peter is happy about it, even though it took some times and rounds. 

# Meeting 2026.09.08
## Participants
* Jürgen Albert
* Guido Grune
* Tim Ward
* Stefan Bischof
* Christoph Rüger
* Peter Kirschner

## Notes
* James asks, where the second implementation for the ServiceLoader comes from
  * Stefan: Mark found some Bugs in the Aicas Implementation, so they explored multiple other Options. The different Options should be discussed in the next Specification Call.
  * James has some concerns. Stefan suggests to wait until Mark is back.
* Stefan shows the progress on the Spec separation in different repositories and asks for feedback and a review especially on the baseline report and the reported changes.
* James asks about the process to start the RFP for the ServiceLoader issue. Stefan asks to wait again for Mark.

  

# Meeting 2026.09.01
## Participants
* Jürgen Albert
* Mark Hoffmann
* Tim Ward
* Stefan Bischof

## Notes
* Stefan: Created 69 Repos for the modular OSGi Specs, together with workflows and checks
  * All Workflows share the same workflow templates
  * History also migrated
  * General Maven Parent POM already pushed to maven central Snapshot
  * ECA Check fails at the moment due to historic committers. Eclipse already agreed to bypass the check for the inital commits
  * Some Points open, but most repos are done
  * Tim: We should start releasing incrementally Spec by Spec and fix issues as we go
* Mark: Wants to move OSGI Rest to JakartaRS 5. 
  * Filed some PRs on the Jakarta Spec API Jars to include the OSGi Contracts. 
  * If Jakarta will not follow the PRs and will not add the contract, we should rebundle them.
  * Mark will update the Specs to cover the new Versions, plus the Client Whiteboard.
* Mark: Will look into JPA next

# Meeting 2026.08.18
## Participants
* Jürgen Albert
* Mark Hoffmann
* Chrsitoph Rüger
* Tim Ward
* Guido Grune
* James Hunt

## Notes
* Mark: Got the Build Process with gradle running again. Old GPG Keys from OSGi remain in place for now. Need to be switched to new Eclipse Key.
* Mark: OSGi Jakarta Rest update to Jersey 4. Failing SSE TCK Test, leads to fix in Jersey itself, as our Tests worked around the misbehavior for Jersey.
  * Will propose some Spec Changes for OSGi to 
* Tim: Stefan is working on integration of new Doc Generation Tim created.
* Christoph: BND 7.4.0 release just finished. Contains the trusted checksum, IP Dash Dependency emitting. 
* James: Prototype of new Service Loader Implementation available. Some Discussion about, how it the current Version works.
* Mark: Has a first Version for SBOM Generator. Currently only provides CyclonDX format. 
  * Mark currently concentrates on Build Time SBOM Generation
  * Next Round will start after that.


# Meeting 2026.06.23
## Participants
* Aurelien Pisu
* James Hunt
* Jürgen Albert
* Mark Hoffmann
* Peter Kirschner

## Notes
* Mark: Update on Gradle release for the OSGi Build. Some Credentials needed and Ticket with Eclipse Opened
* Tim: Will start Work on a Docbook Maven Generator. Question is, where to create it.
  * Mark/Jürgen: OSGi Technology? 
  * Mark will create a Repo for Tim. Name suggestion: OSGi-Build-Tools
  * Tim: More Tools might be needed in the furture.
* Jürgen: Started work on IP Dash bnd integration.
* Peter continues the Gradle Work. Some issues with the bnd build itself. Hopes to complete it today.
* James: Asking about the direction of the ServiceLoader specification as there are 2 different directions, where it might lead. Will be discussed further in the Spec Meeting.

# Meeting 2026.06.16
## Participants
* Aurelien Pisu
* James Hunt
* Jürgen Albert
* Christoph Rüger
* Guido Grune
* Mark Hoffmann

## Notes
* Christoph: First steps on the trusted checksum implementatin, first Draft done. Testcases and Documentation missing.
* Peter: Analysing and identifying Gradle 8 internal dependencies. Still WIP. Will Create a Draft PR with it. Mark will do the review.
* James: ServiceLoader and Security Manager issues are addressed via and RFP. 
* Tim: Implemented Injectable WaitForService, to run tests reliably and faster. Merged in osgi test. Other issue, bnd logging for resolve. Didn't make the 7.3 release cut.
  * TypedEvent Spec would be the a great start and there is a real need for it. Maybe Tim can take over some work from Stefan.
  * Mark expresses the same wish for the Jakarta Rest TCK
* Mark: Done some general update on OSGi JakartaRS Impl. Extracted the Client to a separate bundle. 
* Mark: Wants to start with the SBOM generation and takes the ticket over from Christoph. 
  * James points out his need for the SBOM from the Runtime. Mark agrees.
* Jürgen: Started work on IP Dash bnd integration

# Meeting 2026.05.26
## Participants
* Aurelien Pisu
* James Hunt
* Jürgen Albert
* Christoph Rüger
* Guido Grune
* Thomas Calmant

## Notes
* Kimai Accounts for Thomas and Aurelien are still missing
* Thomas and Aurelian will assign their Ticket and put in some estimation if not already missing.
* Peter Kirschner suggested supporting PGP verification next to the checksum verification. Will be tracked in a separate issue, after Peter is back from his holiday.
* James started on the specification of the ServiceLoader alternative for SPI fly and will create an issue in the OSGi Technology Project for that.

# Meeting 2026.05.19
## Participants
* Aurelien Pisu
* James Hunt
* Jürgen Albert
* Christoph Rüger
* Peter Kirschner
* Tim Ward
* Guido Grune

## Notes
* Guido is currently creating Kimai Accounts for Timetracking
* Christoph presents https://github.com/DataInMotion/OSGi_STF/issues/21
  * trusted checksum verification for maven repositories similar to what maven allows
* General Process for approving Issues to work on:
  * create an issue in this process naming the motivation, quick, not too detailed overview over the solution
  * how it relates to the workpackages
  * a rough estimate in days
* Jürgen wants to postpone the SBOM topic until Mark is back
* Maven and gradle update will be investigated (tickets are created)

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
* Guido Grune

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

# Meeting 2026.04.28
## Participants
* Aurelien Pisu
* Stefan Bischof
* Jürgen Albert
* Christoph Rüger
* Peter Kirschner
* Tim Ward
* Guido Grune

## General Workpackages

Work Package A: Enhancing Developer Tooling and Experience
1. SBOMs, Licence Check & vulnerability scanning for OSGi Applications.
2. Maven 4 and Gradle 9 Compatibility

Work Package B: Core Specification Modernization and Compatibility

1. Complete the javax -> Jakarta Migration across relevant OSGi specifications and corresponding TCKs to ensure alignment with the latest Java EE/Jakarta EE standards.
2. Update OSGi specifications and compatible implementations to fully integrate and leverage modern Java Language Features introduced since Java 1.8 (e.g. Serviceloader mechanism).

Work Package C: Build Pipeline and CI Modernization

1. Migrate core OSGi build processes to the more widely adopted Maven tool to standardize configuration and simplify external contributions.
2. Upgrade all testing dependencies from older versions (e.g., JUnit 3) to JUnit 5 or 6 and other modern frameworks (e.g., Mockito, AssertJ, OSGi Tests).
3. Migrate existing documentation from the complex DocBook format to the more maintainable Markdown.
4. Reorganize the Git Repositories for better clarity and discoverability to lower the barrier to entry for new contributors.

Work Package D: Enhanced Security and TCK Rigor

1. Expand and refine the Technology Compatibility Kits (TCKs) for various specifications (including SOAP and WebSocket) to ensure rigorous compliance across all implementations.
2. Integrate the TCK execution directly into the CI pipelines of all main OSGi implementations to ensure every code change is validated against the official specifications.
3. Develop a mechanism to observe and Assert Events within the OSGi runtime to improve the reliability of integration tests.

## Discussion
- Markdown vs. DocBook
- Contracts between DIM and ...
    - Offer with hourly rate
    - Kimai for time booking (?) verify access for external users

- Repository for organisation of the process
    - public visible
    - setup - Jürgen and Stefan (until next meeting)
- prepare tasks 
    - to avoid conflicts
    - reorder/organize the work packages
- Meeting
    - starting on weekly basis

- Next week topics:
    - everybody prepare list of task

