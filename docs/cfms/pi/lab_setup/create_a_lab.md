---
alias: create_a_lab
---

# Create a Lab

---

## Introduction

To use the CFMS system as Principal Investigator, a lab must exist for the PI in the CFMS. If that is not the case, you need to request the creation of a new lab.

### Lab Type

Each created lab has a *Lab Type* which determines invoicing details and is determined by cost drivers like personnel cost, device cost, maintenance cost, consumables, VAT, overhead and client type.
The most commonly used lab types are described [here](../../getting_started/basic_concepts.md#lab-types).

### Client Type
There are two client types.

**Internal users**
:	UGent users, they are exempt from VAT and overhead.

**External users**
:	Non-UGent users, they are due VAT and overhead, except for some Strategic Research Centers (SOC) from UGent.

## Lab creation

**For internal users (UGent only)**
:   Send an email to cfms@ugent.be with

    - PI email address
    - WBS Element code 
    - Fund Code (I, II, III, IV1, IV2, IX1, IX2, IX3, V)
    - For which core facilities would you like to request lab access
    - [Lab Type](../../getting_started/basic_concepts.md#lab-types)

**For external users (non UGent)**
:   Send an email to cfms@ugent.be with PI email address with

    - Name of the lab/department/company
    - For which core facilities would you like to request lab access
    - [Lab Type](../../getting_started/basic_concepts.md#lab-types)
    
	>[!NOTE]
    > The CFMS Facility Admin will automatically be added as Lab Admin Alternative for 	assisting setting up the lab.

## Lab naming convention
After approval by the Institutional Admin, a lab will be created with a specific naming convention:

- For internal UGent clients:
 `<ZAP first name> <ZAP last name> Type <Type nr> Lab`, e.g. *John Doe Type 01 Lab*.
- For external clients : `<Institution name> - <ZAP first name> <ZAP last name> Type <Type nr> Lab`, e.g. *UZGent - Jane Doe Type 17 Lab*.
- For commercial clients: `<Company name> - <Lead PI first name> <Lead PI last name> Type <Type nr> Lab`, e.g. *FooBar - Tom Smith Type 17 Lab*.

>[!IMPORTANT]
> A PI can manage multiple labs depending on the client type, institution, company, etc.
> Always check on the CFMS page that you selected the correct lab by using the *Lab selector dropdown box* at the top of the webpage.
> 
> ![lab select](../../../assets/img/lab_select.png)
