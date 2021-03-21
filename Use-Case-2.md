### EMR-DHIS2 data exchange 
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

