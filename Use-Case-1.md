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
