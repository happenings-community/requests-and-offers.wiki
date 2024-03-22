# Requests & Offers - hREA Mapping Document

This document details the integration of hREA (Holochain Resource-Event-Agent) concepts within the Requests & Offers - HC/MVP application, focusing on economic flow management.

## hREA Flux Integration

The application's economic flow adheres to the hREA flux model:

`Intent` -> `Proposal` -> `Agreement` -> `Commitment`

This structured approach ensures efficient management of economic activities from initial interest to final commitment.

## Core Features Mapping

### User Profiles

- **hREA Concept**: Person agents
- **Mapping**: User profiles map to Person agents in hREA. Agent relationships, including linking profiles to organizations, requests, offers, and projects, are managed by a custom zome within the application. This zome supports profile retrieval and facilitates agent relationship tracking, laying the groundwork for hREA integration.

### Skills

- **hREA Concept**: Resources
- **Mapping**: Skills are classified as resources in hREA, enabling their tracking and management. They are associated with user profiles, projects, requests, and offers.

### Categories

- **hREA Concept**: Resource Specification
- **Mapping**: Categories map to Resource Specifications in hREA, facilitating resource classification and organization.

### Projects

- **hREA Concept**: Resource Specification
- **Mapping**: Projects are considered Resource Specifications in hREA, representing one or many deliverable resources.

### Organizations

- **hREA Concept**: Organization agents
- **Mapping**: Organizations map to Organization agents in hREA, enabling their tracking and management. As for the user profiles, a custom organization zome is used within the application for managing organization relationships with resources, projects, and proposals.

### Requests and Offers

- **hREA Concept**: Proposals
- **Mapping**: Requests and offers are treated as Proposals in hREA, facilitating their tracking and management as proposals within the network.

### Administrator and Moderation Functionalities

- **hREA Concept**: Governance
- **Mapping**: Administrator and moderation functionalities map to hREA's Governance capabilities, allowing for the management of network economic activities and policy enforcement.

### Search Functionality

- **hREA Concept**: Querying
- **Mapping**: The search functionality leverages hREA's GraphQL querying capabilities, enabling efficient searching of resources, agents, projects, and proposals within the network.

## Intents and Commitments

- **hREA Concept**: Intents and Commitments
- **Mapping**: Intents and commitments map to hREA's Commitments capabilities, enabling users to express varying levels of commitment to resources, projects, requests, offers, or organizations.

## Questions for Further Exploration

- How can intents enhance the matching process for resources, agents, projects, and proposals? I think we would use intents (the primary intent of each proposal) to do the matching, nothing else is needed. Each primary intent knows the agent making the offer or request.  It also knows the resource specification, and the classifications (categories; and do we need multiple resource specifications for skills?).  So it would match on category and resource specification basically.
- How do commitments and intents interact to ensure the network's economic flow?  A commitment "satisfies" an intent.  So if we want to (but we don't have to) record the commitment(s), we would create that relationship.  And at the same time, the user could mark the intent "finished" if the commitment fully satisfies the intent and they don't want it published any more.
- How can projects and organizations negotiate agreements using intents, requests, and offers? If there are 2 (or more) related commitments that satisfy intents (usually a primary and a reciprocal one, like you will work for 6 months and I will pay you $50/hour in reciprocity for your work), then those are tied together by an agreement.  (I don't know how much of this should be in the app.)  The other part of your question might be do we support the communication around coming to an agreement.  That isn't in hREA, but could be a separate chat app that we could integrate, or could be done outside the app thru email etc.
- Can intents target specific skills or categories to express special interest or project preferences?  Yes, they almost always would do that, either or both.
- How can hREA manage the governance and administration of the network? hREA doesn't include permissions itself, but they can be added based on agent relationship roles, if we implement that part.
- How to distinguish between Categories and Skills Resource Specifications? If people will list only one skill per intent/proposal, then the skill is a resource specification (Intent.resourceConformsTo), and the categories are classifications (Intent.resourceClassifiedAs)
- How can Projects' deliverable Resources be expressed as proposals, intents, and commitments? This might depend on what a project is in hREA, and if the deliverable is promised by the developer, or if the deliverable is the output, which will be delivered by the whole team.  But generally a deliverable is a commitment that references a resource specification for the deliverable.  Then when it is delivered, there is an economic event that fulfills that commitment and creates an economic resource that conforms to the resource specification.
