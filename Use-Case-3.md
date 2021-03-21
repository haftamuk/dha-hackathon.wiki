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