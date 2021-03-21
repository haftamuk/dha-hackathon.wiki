# Health Information Exchange Hackathon 

## Background 
The concept of Standards and interoperability is among the three foundational strategic pillars of the Ethiopian National digital health strategy. And it has been given a priority in its adoption and implementation by the National Health Information system (HIS). In the coming ten years, the government and its implementing partners plan to introduce standards that facilitate smooth data collection and exchange across multiple health information systems and services. 
Looking at the current digital health systems in Ethiopia, it is easy to witness the practice and efforts in implementing different points of service and institution-based applications on the ground. But currently, almost all those application systems are either not standardized or desperate enough to create communication in between. One of the major activities to support the national digital health strategy is the eHealth Architecture road map. This roadmap aspires implementation of different shared services to facilitate the exchange of information between participating applications. Practices of standardization and interoperability between systems should be introduced and implemented following the architecture roadmap taking shared health services as major players.
A defined milestone with details of implementation specification helps realization the maturity process towards the desired stage. Initial practices in data standardization and interoperability among domain-specific applications have shown us a promising future. Experiences are there in the exchange between MFR/DHIS2 and eCHIS/DHIS2. As the idea of data standard and interoperability is new to our HIS, technical gathering and events are necessary to capitalize the practices and activities so that all stakeholders come to the same level of understanding. 
Awareness creating technical events can support stakeholders' engagement in pushing forward the implementation and piloting process of those desperate applications. Hackathons and connecthatons privilege professionals around the eHA community to understand the benefit of having a business architecture that entertains every participant’s desire towards digitalization and data use. Besides, new graduates of Information Technology take advantage of such events to familiarize themselves with the health system business process. The awareness creation helps as a bridge newcomer to the health information system get a brief look at the profession and join the area as developers, and implementers. 
This concept note briefs the benefit of conducting hackathons and connecthtatons. It also discusses the pre-hackathon, hackathons, and post-hackathon procedures and activities. Use case and user story preparations, as prerequisites before the event, helps participants get an insight into the area of expertise and understand the expectations and outcomes of the event. On top of that, the schedule and post-hackathon engagements are also discussed in brief. 
## Rationale 
eHA is an architecture blueprint. Implementation of each component and process framework is the ultimate goal of eHA. So, socializing eHA by conducting hackathons can serve as a means to solve actionable interoperability problems following the eHA technical specification.  
## Objective 
This hackathon focuses on health information exchange. Participants are expected to work on a given use case to integrate participating systems. The integration should be mediated by Open Health Information Mediator (OpenHIM). Participants are expected to demonstrate a working prototype where both participating systems exchange data.
Familiarizing eHA for young IT graduates and encouraging them to join the health information system.  
Demonstrating solutions for health information exchange Process and technology challenges.
## Pre-Hack 
The pre-Hack session is a time frame between the end of the selection process up to the eve of the hackathon day. In this window time, participants and organizers are expected to perform the below listed preliminary activities to ease the overall hackathon process.
* Conducting one-day Introductory zoom session 
* Presentation on Ethiopian Health System: zoom session to familiarize participants with the Ethiopian Health System in general and the HIS in particular. This day-long workshop can tell where the knowledge of the participants stands in terms of their technical and environmental understanding.
> The three-tier structure 
> WHO building blocks.
> HIS is one building block 
> Existing HIS goods 
> HMIS indicator definition
* Facilitating Architecture, data standard, and interoperability course: Follow and direct participants to take OpenHIE architecture, data standards, and interoperability courses. 
* Working environment and setup:
* Setting up all the participant applications in a central server.
* Setting up OpenHIM. 
* Compiling and providing necessary resources and reading materials that describe each participating application’s technical details.  
* Defining Operational constraints 
> Intermittent power and internet access 
### Inform must-have tools 
* Postman
* Code editor (E.g., Atom, Visual Studio Code, sublime)
* Hack
## Use Case 1: 
### DAGU-EMR data exchange  
Dagu / eAPTS as an application for stock pharmacy maintains the drug and medication lists of a given facility at a dispensing unit level. On the other hand, a dispensary pharmacy which is part of the EMR system deals with a single order. On the other hand, clinicians use the EMR system to prescribe medication for a patient so that the prescription is directly sent to the pharmacy. That is why the integration of EMR and DAGU is needed to make sure if a medication is available and the transaction goes smoothly. 
### Participating components 
DAGU (eAPTS), EMR

### Actors 
Dispensary pharmacy, stock pharmacy  
### Trigger
Dispensary pharmacy checks for the existing medication in the store pharmacy and updates the shelf status accordingly so that the clinician can access the list and order.
### Preconditions 
The existing medication list in the store pharmacy and what is registered in the facility Dagu software should be identical.
Terminology and disaggregation between participating systems should be identical referring to the Ethiopian national drug list.
### Normal Flow 
Facility store pharmacies collect medication and related items from Ethiopian pharmaceutical agencies or other vendors and update the Dagu software with the existing stock information details. The store pharmacy serves as a single source of truth.
Dispensary pharmacy collects medications for the facility drug shop to entertain medication orders coming from clinicians.
Clinicians order medication based on existing information concerning medication type, form, and other needed disaggregation. 
### Postconditions
Dispensary pharmacy and store pharmacy will be on the same page concerning drug and other medication facility information. 
### Alternative flows:
There is no alternative flow 
### Exceptions
No exceptions 
### Priority 
High 
### Frequency of use 
On trigger 
### Assumptions 
LAN exists and there is full EMR implementation which includes dispensary pharmacy as part of the EMR system.
Related misuse cases 
Trying to order medication that does not exist in the facility.
### User Story:
 As a dispensary pharmacy, I want to import and define existing medications from the Dagu store pharmacy application so that clinicians could order medications for clients.

### UseCase 2: EMR-DHIS2 data exchange 
A point of service application such as EMR deals with individual patient details. But after all information of individuals gets aggregated to abstract registers and reported based on the list of the national indicators. So, the need for different disaggregation and data sets in defining a given report comes with the use of a standardized HMIS system. Our country's HMIS uses DHIS2 as a system. So, to automatically generate, collect and sync periodic reports interoperability between these systems is much needed.
### Participating components
- DHIS, EMR 
### Actors 
- EMR user(clinician), DHIS2 user (HIT)
### Description 
A point of service application such as EMR deals with individual patient details. Information of individuals gets aggregated to abstract registers and reported based on the list of the national indicators. So, the need from different disaggregation and data sets in defining a given report comes with the use of a standardized HMIS system. Our country's HMIS uses DHIS2 as a system. So, to automatically generate, collect and sync periodic reports interoperability between these systems is much needed.
### Trigger
HMIS focal persons initiate periodic HMIS disease, service, or other reports to be generated from the Full-EMR system to DHIS2. 
### Preconditions 
The Full EMR system captures all data elements and datasets to summarize the report by the revised HMIS indicator.
### Normal Flow 
Full EMR systems collect all needed data to be aggregated.
The DHIS2 system should collect all periodic data from the EMR systems at a single cost of a click. 
### Postconditions
HMIS report of the facility is collected and ready for analysis and use. 
### Alternative flows:
There is no alternative flow 
### Exceptions
No exceptions 
### Priority 
High 
### Frequency of use 
On trigger 
### Assumptions 
- LAN exists and there is full EMR implementation which includes dispensary pharmacy as part of the EMR system.
### Related misuse cases 
- Not following the HMIS reporting period as a way of integration.
### Data Elements
### Antenatal Care coverage –First visit
#### Total Number of pregnant women that received ANC First visit by gestational week => sum

1. less than 16 weeks gestation
2. greater than 16 weeks gestation
#### Number of pregnant women that received ANC first visit by maternal age=> sum 
1. 10-14 yr
2. 15-19 yr
3. greater 20 yr
#### Antenatal care coverage – four visits
#### Total number of pregnant women who made four antenatal care visits disaggregated by maternal age => sum
1. 10-14 yr
2. 15-19 yr
3. greater 20 yr

> Please note: looking at the JSON file the week and date of birth will help you find out the data elements related to the gestation age and age category
### User Story:
 As an HMIS focal person, I want to import and define existing HMIS reports from EMR applications so that my DHIS2 gets populated with the periodic data.


### Use Case 3 eCHIS/DHIS2 data exchange 
Ethiopia’s health system is decentralized and most of the service is given at health post and health center settings. Data exchange between eCHIS and DHIS2 is needed to reveal the continuum of service and care of individuals. 
### Participating components
eCHIS, DHIS2

### Actors 
eCHIS, DHIS2, IOL
### Trigger
The data exchange is triggered with a configured schedule of regular time interval(You can consider every end of the month)
### Preconditions 
eCHIS is used to report routine MNCH data
MNCH family planning data elements are identified and eCHIS contains those data elements 
### Normal Flow 
A mediator at the IOL is triggered at the end of a given month
The mediator retrieves raw data of identified MNCH data elements from eCHIS The mediator translates data elements id from a terminology service
The mediator builds an aggregated report at a facility level submit the aggregate report to DHIS2 Receive data storage confirmation from DHIS2
### Postconditions
Facility level aggregate MNCH data elements are availed on DHIS2
### Alternative flows:
eCHIS and/or DHIS2 systems are unreachable rerun the mediator and notify unreachability via email
### Exceptions
No exceptions 
### Priority 
High 
### Frequency of use 
On trigger 
### Assumptions 
In order to enable eCHIS and DHIS2 exchange data, the following systems are assumed functional:
- Terminology service
- Facility Registry Or simulation services are used
### Related misuse cases 
- Direct data entry to DHIS2 
### Data Elements
### Contraceptive Acceptance Rate 
#### Total new and repeat acceptors, disaggregated by age => Sum
##### New Acceptors by age => Sum
1. 10-14 yr
2. 15-19 yr
3. 20 - 24 yr
4. 25 -29 yr
5. 30 -49 yr
##### Repeat acceptors by age => sum
1. 10-14 yr
2. 15-19 yr
3. 20 - 24 yr
4. 25 -29 yr
5. 30 -49 yr
#### Total new and repeat acceptors, disaggregated by	
##### New Acceptors by method=> Sum
1. Oral contraceptives
2. Injectable
3. Implants
4. IUCD
5. Others
##### Repeat acceptors by method=> sum
1. Oral contraceptives
2. Injectable
3. Implants
4. IUCD
5. Others


## Post-Hack 
Participants will be part of the eHA socializing program. A procedure to accommodate them in eHA local community and help them be part of the growing process. 



