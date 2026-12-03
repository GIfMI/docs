---
alias: lab_workflow
---

# Lab Workflow

---

The flowchart below provides an overview of the complete lab setup and user onboarding process in the CFMS. It illustrates the interactions between the PI/Lab Admin, Facility Admins, and users, from lab creation and access management to reservations and invoicing.

Depending on the situation, certain steps may not be required. For example, a lab may already exist, a user may already be registered in the CFMS, or the necessary access may have been granted previously. The workflow should therefore be viewed as a reference process covering all possible steps.


```plantuml

@startuml

' ### DIAGRAM WITH COLORED BOXES AND NOTES ###

@startuml

' ### TITLE ###
skinparam TitleFontSize 20
title Setup of a lab in the CFMS

' ### GENERAL SETTINGS ###
skinparam ConditionEndStyle line

' ### DIAGRAM ###
start

:**Initiate the setup** 
====
- Contact the FA for help setting up the lab
- Send information:
    Company/Institution, Department, Lab
    Principal Investigator
    Funding source; <<#F1A42B>>
  note right 
    For external users: contact the Facility Manager
    for instructions on setting up a contract.
    
    A contract is required to be able to reserve
    instruments in the facility.
  end note

:Determine the [[basic_concepts#user-rolesclient-types client type]]; <<#2D8CA8>>
  note left
    The client type determines the inclusion/exclusion
    of cost drivers such as personnel cost, device cost, 
    maintenance cost and consumables and VAT, 
    overhead and margin.
  end note

:Request DA/IA to create a lab; <<#F1A42B>>
note right
  The lab will be created by a high-level manager
  of the software and takes some time.
  Request lab creation a week in advance.
end note

:[[../user/register_in_cfms Register]] in CFMS; <<#F1A42B>>
note left
  Every user, internal and external, needs to 
  register in the CFMS.
end note

:[[../user/access/facility_access Request lab-level access to facility]]; <<#F1A42B>>
note right
  The DA/IA usually have already approved 
  **lab-level** access of the facility, so 
  this step can often be skipped.
  Facility access request on **lab-level** 
  is required to be able to make reservations.
end note

:Approve facility access request; <<#2D8CA8>>

:Update lab information
- Contact information
- Billing information; <<#F1A42B>>
  note right
    The billing information is required to 
    be able to make reservations
    Add all applicable account codes to 
    the billing information.
  end note

split
  :Add existing users; <<#F1A42B>>
  note left
    The PI/Lab Admin can add users which 
    are already registered in the CFMS.
  end note
split again
  :[[../user/register_in_cfms Register]] in CFMS; <<#71A860>>
  note right
    Every user, internal and external, 
    needs to register in the CFMS.
  end note

  :[[../user/access/lab_access Request access to lab]]; <<#71A860>>
  note right
    Users must register with the lab
    to be able to reserve instruments.
  end note

  :Approve lab access request; <<#F1A42B>>
  note right
    Can be done automatically, depending
    on the lab configuration.
  end note
end split
 
:Update user account code; <<#F1A42B>>
  note right
    A user must have access to at least 
    one account code to be able to make
    reservations.
  end note

:[[../user/access/facility_access Request user-level access to facility]]; <<#71A860>>
  note left
    Facility access request on **user-level** is required
    to be able to reserve instruments.
    It is important to note that the FA can only take over 
    the role of the PI in the CFMS if the PI has also 
    requested user-level access to the facility.
  end note

:Approve facility access request; <<#2D8CA8>>

:Appoint Lab Admin; <<#F1A42B>>
note left
  This step is optional and only useful when the
  PI needs support in the lab management.

  Lab Admin Alternatives usually support the 
  PI/Lab Admin for user management and invoicing.
  This is usually a proxy from the back office.
end note


:[[../user/access/instrument_access Request access to instruments]]; <<#71A860>>
note right
  Instrument access request on **user-level**
  is required to be able to reserve instruments.

  This step is only necessary for users who need
  to reserve instruments.
end note

:Approve instrument access request; <<#2D8CA8>>

:[[../user/reservations/reservations#make-a-reservations Make reservations]]; <<#71A860>>

:Happy scanning; <<#71A860>>

:Sending invoices; <<#F1A42B>>
note left
  The FA will send out invoices on a quarterly basis.
end note

:[[../pi/invoice_management/open_invoices Process the invoices]]; <<#2D8CA8>>
  note right
    The PI/Lab Admin processes the invoice including 
    reviewing and approving within 14 days.
    For Internal clients (UGent), this will be done 
    automatically in the CFMS.
    For External clients (non-UGent), the process
    is slightly different. You will be contacted
    by a member of CORE GIfMI.

  end note


stop

' ### LEGEND ###
skinparam legendBackgroundColor #FFFFFF
skinparam legendBorderColor #FFFFFF
skinparam legendEntrySeparator #FFFFFF

legend top
  <#FFFFFF,#FFFFFF>|     |= __Actors__ |
  |<#2D8CA8>| FacilityAdmin|
  |<#F1A42B>| Principal Investigator (PI/Lab Admin)|
  |<#71A860>| User (U) |
endlegend

@enduml
```

