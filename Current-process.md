## Current Process 

The current non-digitalized process was modeled using Camunda. The BPMN diagram represents “VIA Solutions AG” as a “pool” containing three main lines, namely: Quality Assurance, Biopharma Department, and Operations. Within the lane, “Operations” three sub-lanes are included, namely: Sales, Scientific operations, and Quotation Office. Within the lane “Biopharma Department” three sub-names are included namely: MS Team, Project Leader, and Logistics. Furthermore, the sub-line “MS-Team” is additionally divided into a laboratory and a Team Leader line. The customers of “VIA solutions AG” are represented by a black-box pool over the whole organization. This complexity of an organization is needed, as for every customer inquiry for analysis; a high knowledge about the molecule to be tested, the analytical method, regulatory affairs, legal aspects, sales aspects are elementary. As the needed knowledge is split between the different lanes, draft versions of the analytical protocol and the quote are sent between the lanes very often. The main tasks of every lane are explained in the following table: 

# TABLE

# PICTURE

### In deep explanation 

In the following detailed explanation of the above presented BPMN diagram is given: 

* Start EventIs a customer request (often by E-Mail) 
* Check of request the request is placed on a salesperson, however, this person often just forwards the request directly to the scientific operations in case it is an order placed for the biopharma department 
* Review of the request is done by scientific operations 
* Scientific and plausibility check is done by the corresponding team leader 
* Collection of missing information is done by scientific operations, however here often information is collected which is not always useful for the lab and important lab information are forgotten 
* Writing of draft Quotations is done manually by the team leader of the corresponding team leader 
* Writing of the final Quotation is done on the basis of the quotation draft by the quotation office 
* Quotation reviews are done by scientific operations and forwarded to the customer. At this stage, the timeline is not clarified yet for sure and the capacity planning is taking place in a more concrete way 
* Quality agreement in case the customer is new a quality agreement written by the quality assurance department 
* Writing project plan the project plan is written by the project leader. At this stage, the timeline is clarified. In rare cases, at this stage, the quotation is still not signed. 
* Preparation for lab work includes setting up the LIMS project, the registration of samples, and the creation of specific lab tasks 
* The lab work (lab tasks) are performed 
* Review of data is done by the quality assurance line and the team leader 
* End event is represented by the final results 