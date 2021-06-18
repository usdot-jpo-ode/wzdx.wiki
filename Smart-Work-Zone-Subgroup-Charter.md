## **PURPOSE**
The Work Zone Data Exchange (WZDx) Smart Work Zone Subgroup shall review and recommend the inclusion of smart work zone data in the WZDx Specification to the Work Zone Data Working Group (WZDWG). The Smart Work Zone Subgroup will be the lead steward in proposing the means and necessary documentation/process for adding smart work zone data as an element within the WZDx Specification. Specifically, the subgroup will be extending the existing static work zone information to include dynamic, real-time data, different data sources, and diverse devices from smart work zones. This subgroup is open to all WZDWG members.

## **AUTHORITIES**
The Smart Work Zone Subgroup is chartered under the WZDWG, which itself is chartered under the Federal Geographic Data Committee (FGDC) Transportation Subcommittee.
## **SCOPE**
The WZDx Smart Work Zone Subgroup will provide leadership and direction in the use and development of the smart work zone data. The subgroup will be accountable to and provide recommendations to the WZDWG. The subgroup will also propose a means for extending the WZDx Specification to include Smart Work Zone Data ("smart data"). Smart data includes - but is not limited to - field device information and traffic metric data. The implementation of smart data will be a component of the WZDx Specification, being added as a new type of road event, i.e., a "smart work zone" road event. The subgroup will be primarily responsible for answering questions regarding the smart work zone event type and device applications and refining the smart data capabilities of the WZDx Specification over time to include new features such as new smart work zone device types. This subgroup will work on a similar development timeline as the other WZDx Subgroups, offering incremental updates and refinements to the WZDx Specification on an iterative basis.

The documentation, structure, and content of the smart data would be presented publicly through a new open-source repository on GitHub, maintaining a separate branch off of the existing WZDx GitHub Repository but retaining reference to the WZDx Specification (so as not to duplicate information or create a hard-to-maintain scenario for the specification). Smart data's inclusion in the WZDx Specification will be designed in a way and maintain a process so that, as circumstances dictate, it can be easily incorporated into the WZDx Specification repository, if/as desired by the WZDWG or WZDx Specification Update Subgroup in the future.

## **OBJECTIVES**
The Subgroup shall:
1. Create a new branch on the existing open-source WZDx GitHub repository site where subgroup information will be hosted while concurrently maintaining a process for the site's integration with that of the WZDx Specification repository in the future (if and as necessary).
2. Organize the defined, smart data in a new road event type, i.e., "smart-work-zone," which inherits the "work-zone" road event type already within the WZDx Specification.
3. Define the required fields and data sources for road event-level smart work zone data.
4. Define smart work zone field device types and configuration details and device data (such as health status and operational metrics) for each device type.
5. Develop documentation describing the new fields in detail, as well as how the smart work zone event type should be used and how it specifically fits into the context of the WZDx Specification (optional).
6. Develop examples and JSON schema validation for the new smart work zone and field device information.

## **ACTIVITIES**
Activity / Milestone | Tentative Date
--- | ---
| <ul>**Item 1: Hold Kick-Off meeting for the WZDx Smart Work Zones Subgroup**<li>Introduce Subgroup Co-Chairs to potential members and review the Charter and proposed work activities</li><li>Review MassDOT's SWZ Vendor API specification document, which details all road event-level smart data and field device information</li><li>Provide overview of the new branch of WZDx GitHub dedicated to SWZrelated information</li><li>Review meeting schedule and action items to outline steps to develop optional specification for “smart data” as part of this development cycle</li></ul> | June 14, 2021
| <ul>**Item 2: Use MassDOT Vendor API specification as the base for discussion and formation of a draft for the WZDx smart work zone and field device objects**<li>Engage new members of the SWZ Subgroup to obtain feedback on existing API and where new event types and device applications are needed</li><li>Expand or revise the Vendor API objects to create a draft of road event smart work zone information and specific field device objects</li><li>Meet with subgroup members to review the draft objects</li></ul> | July 19, 2021
| <ul>**Item 3: Revise draft smart work zone and field device objects and create GitHub issues for each new object**<li>Use discussion from previous subgroup meetings, supplemented with co-chair internal discussion, to create GitHub issues for road event-level changes and each new field device</li><li>Notify subgroup members once the issues are available and request comments via the issue discussion thread.</li><li>Meet with subgroup members to review the issues and comments</li></ul> | August 16, 2021
| <ul><li>Finalize all technical and editorial changes to WZDx Specification – comprehensive QA/QC of new changes including a review and comparison to existing standards, as necessary</li><li>_Deadline for technical/editorial changes to the WZDx Specification with associated reference implementation and feed examples is **September 16, 2021**_</li></ul> | August 26, 2021
| <ul><li>Review draft WZDWG presentation materials outlining the proposed changes to the specification</li><li>Coordinate WZDWG presentation with other WZDx Subgroups and manage any interdependencies in timelines</li><li>_Deadline for merging and finalizing new release branch is **October 14, 2021**_</li><li>_Deadline for finalizing the WZDWG presentation is **October 14, 2021**_</li></ul> | September 23, 2021
| <ul><li>Present proposed WZDx Specification changes to the WZDWG and initiate member voting timeline (10 business days)</li><li>_Coincides with the WZDWG semi-annual meeting, expected to be held around **October 28, 2021**_</li></ul> | October 28, 2021
| <ul><li>Update GitHub references, perform final QA/QC of specification, craft specification release notes, perform issue/pull request backlog grooming, and craft other documentation, as necessary</li><li>_Deadline to prepare necessary release announcements and publish the next version of the WZDx Specification by **November 2021**_</li></ul> | November 2021

## **CO-CHAIRS**
The WZDx Specification Update Subgroup Co-Chairs shall be from organizations that are active in the development and application of policies related to the creation, publication, consumption, mapping, and analysis of data relevant to the mission of the WZDWG. The subgroup shall have a minimum of two (2) and a maximum of four (4) co-chairs that represent both data producers and users. Co-chairs will have administrative (“admin”) rights on the WZDx Specification GitHub repository in order to manage issue and pull request backlog grooming, as well as the general specification update process. 

## **PROCEDURES**
1. Subgroup meetings shall be held at the request of the co-chairs and conducted as frequently as needed in order to meet subgroup objectives. Tentative meeting dates are posted above. 
2. Meetings will be held in-person or virtually. 
3. Agenda items will be coordinated amongst co-chairs and/or other subgroup members and will be available at least five days in advance of proposed meeting dates.
4. The charter for this subgroup shall be reviewed and updated as deemed necessary by subgroup leadership.
5. Issues and conflicts that need to be resolved will be relayed promptly to the WZDWG chair and/or co-chairs for schedule and resolution.
6. The subgroup may establish additional rules and procedures for conducting business.

## **COORDINATION RESPONSIBILITIES**
The subgroup will employ the tools best suited to meet objectives and perform responsibilities, e.g., the use of teleconferences, GitHub, and web meetings to advance specification development. Subgroup co-chairs will coordinate activities with other WZDx Subgroups, the larger WZDWG, the FGDC Coordination Group, and other appropriate parties that are necessary to accomplish key activities; effectively growing the geospatial community.

## **REPORTS**
The subgroup shall develop an annual summary of accomplishments and planned activities that shall be presented to the WZDWG Chair.

The WZDWG Chair may request that the subgroup prepare special reports, white papers, technical papers, briefings and the like to address pertinent issues, cross-cutting activities, and/or urgent matters consistent with larger FGDC community needs. These requests may come from one or several FGDC offices - the Office of the Secretariat, Coordination Group, or Member Agencies. The WZDx Specification Update Subgroup, through the WZDWG Chair, will submit content for the FGDC Annual Report each year, as requested by the FGDC Secretariat.

The subgroup shall publish information about its activities on the WZDx GitHub wiki page (https://github.com/usdot-jpo-ode/jpo-wzdx/wiki). References may need to be established between independent sites, the FGDC Transportation Subcommittee site, and the GitHub repository.


## **APPROVALS**
This Charter will remain in effect until amended, replaced, or terminated by the WZDWG Chair, the Transportation Subcommittee Chair, the FGDC Steering Committee, or the FGDC Coordination Group.

This charter shall be posted on the GeoPlatform Communities web site at https://communities.geoplatform.gov/ngda-transportation/work-zone-data-working-group/ as well as on the Work Zone Data Exchange GitHub wiki page - https://github.com/usdot-jpo-ode/jpo-wzdx/wiki.
