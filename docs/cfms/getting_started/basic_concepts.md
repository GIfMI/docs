---
alias: basic_concepts
---

# Basic Concepts

---

The documentation on this site uses terms defined by the CFMS.
Below is a list of terms with explanation in the context of the CFMS and how they are implemented for GIfMI specifically.

## Lab vs Facility

**Facility**

:  A facility refers to an entity providing scientific expertise, services and research infrastructure. Practically at GIfMI, this includes all equipment like the scanner and peripherals, the mock scanner and rooms but also the expertise of the team.

**Lab**
:  A lab is a group of one or more people headed by a Principal Investigator managing the lab. Members of the lab can reserve infrastructure of the facility with approval of the PI.

## User types
The CFMS heavily relies on hiearchically organized *user types*, each with distinct responsabilities and permissions.
A user type has also the same permissions of the types lower.
From high to low permissions:

**Institution Admin (IA)**
:   - Manages and configures the software on institution level.
    - Provides support and troubleshooting assistance to facility admins and department admins as needed.

**Department Admin (DA)**
:   - Manages and configures the software on department level.
    - Provides support and troubleshooting assistance to facility admins and department admins as needed.

**Facility Admin (FA)**
:   - Manages and configures the software on facility level.
    - Provides support and troubleshooting assistance to users and PI/Lab Admins.
    - Organizes the billing process.

**PI/Lab Admin (PI/LA)**
:   - Oversees and manages the lab's activities.
    - Manages users and user permissions within the lab.
    - Manages user's budgets.
    - Involved in the the billing process.

**Lab Admin Alternative (LAA)** 
:   - Acts as a substitute for the PI/Lab Admin.
    - Mainly intended for personnel handling invoices.

**User (U)**
:   - Reserves research infrastructure using the CFMS.

>[!NOTE]
> - All user types are also default users. All information for Lab Users is also applicable to PI’s.
> - In case of problems or support requests, the FA can take over any user role once the user is registered to the facility.

## Client types

The CFMS distinguishes between two client types, which are used to determine the inclusion/exclusion of cost drivers such as personnel cost, device cost, maintenance cost and consumables and VAT, overhead and margin.

**Internal users** 
:   UGent users, they are exempt from VAT and overhead.

**External users**
:   Non-UGent users, they are due VAT and overhead\*.

	\* except for some Strategic Research Centers (SOC) from UGent

## Lab types

Each lab is assigned a *lab type*. 
The lab type assigned to a lab is a number determined by some parameters:

- **Client types:** internal or external
- **Cost drivers:** personnel, device, maintenance, consumables.

    Some cost drivers do not apply to specific lab types.

The most common lab types used at GIfMI are below.

| **Type nr** | **Description**                                   | **Internal/External** | **Personnel<br>cost** | **Device<br>cost** | **Maintenance<br>cost** | **Consumables** | **VAT** | **Overhead** |
|-------------|---------------------------------------------------|-----------------------|:---------------------:|:------------------:|:-----------------------:|:---------------:|:-------:|:------------:|
| **Type 01** | Internal Academic                                 | Internal              |           1           |         1          |            1            |        1        |   no    |      no      |
| **Type 07** | European funded                                   | Internal              |           1           |         0          |            0            |        1        |   no    |      no      |
| **Type 17** | External Academic<br>Industry sponsored<br>UZGent | External              |           1           |         1          |            1            |        1        |   yes   |     yes      |
| **Type 23** | European funded                                   | External              |           1           |         0          |            0            |        1        |   no    |      no      |

The consequence of this system is that a PI with multiple affiliations or sources of funding might have multiple labs with a different type.
A few examples:

- A PI with an FWO grant and an ERC grant will manage a Type 01 and Type 07 respectively.
- A PI with an UGent WBS-element will manage a Type 01 lab.
- A PI with an BOF grant and an UGent WBS-element or cost center will manage a Type 01 lab.
- A PI from a research institution outside the AUGent will manage a Type 17 lab.


## Instruments
A facility often houses *instruments* which can be reserved by the users of the facility.
Below is a list of instruments available at GIfMI. This list is subject to changes and will be update here.

| **Instrument**                    | **Short name**   | **Description**                                                                  |
|-----------------------------------|------------------|----------------------------------------------------------------------------------|
| Siemens Magnetom Prisma Fit       | Prisma FIT       | 3T MRI Scanner                                                                   |
| Hipppocampus meeting room         | Hippocampus      | Meeting room next to console room                                                |
| TMS lab                           | TMS lab          | TMS room                                                           |
| MRI simulator                     | MRI Simulator    | MRI Simulator room                                                               |
| Physiological monitoring - BIOPAC | PhysMon - Biopac | MRI compatible physiological data acquisition system                             |
| MR Elastography                   | MRE              | MR Elastography module including hardware, sequence and post-processing software |
| Eyetracker                        | Eyetracker       | MRI compatible eyetracking system                                                |
| FUNStar                           | FUNStar          | fBIRN compliant phantom for fMRI                                                 |

## Services
A facility can also offer *services* which can be reserved by the users of the facility.
For now, GIFMI does not offer specific services in the CFMS.

Contact GIfMI if specific services are needed.

## Categories and Groups
All instruments are organized in *categories* and *groups*.
Categories and groups can be useful when using the [[instruments_page#4-instrument-filter|Instrument Filter]] on the [[instruments_page]] page.

| **Category** | **Group**     | **Instrument**                                                               |
|--------------|---------------|------------------------------------------------------------------------------|
| Spaces       | Labs          | Prisma Fit, TMS lab, MRI Simulator                                           |
|              | Rooms         | Hippocampus                                                                  |
|              | Phantoms      | FUNSTAR                                                                      |
| Equipment    | Peripherals   | Stimulus Presentation, Physiological monitoring, Eyetracker, MR Elastography |
|              | Scanners      | Prisma Fit                                                                   |
|              | Other         | MRI Simulator, TMS lab                                                       |
|              | MRI           | Prisma Fit, Hippocampus                                                      |
|              | fMRI          | Prisma Fit, Hippocampus, Physiological monitoring, Eyetracker                |
| Services     | MRE           | Prisma Fit, Hippocampus, MR Elastography                                     |
|              | TMS           | TMS Lab                                                                      |
|              | MRI Simulator | MRI Simulator                                                                |

## Session types
When reserving a resource, one needs to select a *session type*, defining the price.
The session type for your study depends on the lab type, source of funding and application.
The available session types are subject to changes. The list below will be update if applicable.
The list of available session types at reservation is prefiltered by the user's lab and funding configuration.

| **Session type**                     | **Description**                                                               | **Status**   | **Color**                                                                         |
|--------------------------------------|-------------------------------------------------------------------------------|--------------|-----------------------------------------------------------------------------------|
| **Standard - Internal Academdic**    | Standard session for academic research with UGent-based funds                 | All users^1^ | <span style="background-color: #c3f0ab; color: black; padding: 5px">Green</span>  |
| **Standard - External Academic**     | Standard session for externally funded academic research                      | All users^1^ | <span style="background-color: #c3f0ab; color: black; padding: 5px">Green</span>  |
| **Standard - Industry Sponsored**    | Standard session for industry sponsored research                              | All users^1^ | <span style="background-color: #c3f0ab; color: black; padding: 5px">Green</span>  |
| **Standard - UZGent - Clinic**       | Standard session for UZGent studies with UZGent funding                       | All users^1^ | <span style="background-color: #c3f0ab; color: black; padding: 5px">Green</span>  |
| **Standard - UZGent - Industry**     | Standard session for UZGent studies with industry sponsored funding           | All users^1^ | <span style="background-color: #c3f0ab; color: black; padding: 5px">Green</span>  |
| **Standard - UZGent MBV - Clinic**.  | Standard session for UZGent Radiology studies with UZGent funding             | All users^1^ | <span style="background-color: #c3f0ab; color: black; padding: 5px">Green</span>  |
| **Standard - UZGent MBV - Industry** | Standard session for UZGent Radiology studies with industry sponsored funding | All users^1^ | <span style="background-color: #c3f0ab; color: black; padding: 5px">Green</span>  |
| **Development**                      | Session focused on basic development                                          | All users^2^ | <span style="background-color: #c3f0ab; color: black; padding: 5px">Green</span>  |
| **Pending funding**                  | Session with pending funding                                                  | All users^3^ | <span style="background-color: #feffcc; color: black; padding: 5px">Yellow</span> |
| **GIfMI Operations**                 | General operations for GIfMI staff                                            | GIfMI Ops^4^ | <span style="background-color: #cadfea; color: black; padding: 5px">Blue</span>   |
| **Training**                         | Training sessions for users                                                   | GIfMI Ops^4^ | <span style="background-color: #efcb74; color: black; padding: 5px">Orange</span> |
| **Education**                        | Educational sessions                                                          | All users^2^ | <span style="background-color: #e8c8f4; color: black; padding: 5px">Violet</span> |
| **Seed Funding**                     | Sessions for approved seed funding.                                           | All users^5^ | <span style="background-color: #efcb74; color: black; padding: 5px">Orange</span> |

1. The correct session to select depends on each study and will be communicated when allocating the GSB number.<br>
    This depends on the client type and the source of funding.
2. This session type can only be used after approval by the GIfMI Ops team.<br>
    Not all clients will see this session type at reservation.
3. Fund details for external clients may not yet be known by the CFMS. <br>
    In the meantime, these clients can make reservations with this session type.<br>
    This session type may only be selected after approval by the GIfMI Ops team.
4. These session types are reserved for the GIfMI Ops team.<br>
    They will be visible in the calendar but not at reservation.
5. This session type can only be used after successfull application for a seed funding.

> [!NOTE]
> The specific *Standard* session type depends on the client and funding source.
> The correct session type for a new study will be communicated before the start of a study.
> Please always check if the session type is correct at each reservation.

## Lab naming convention
Labs are named by a convention based on the name of the lead PI and client type.
These are the names which will be visible when logging in in the CFMS.

- For internal UGent clients:
 `<ZAP first name> <ZAP last name> Type <Type nr> Lab`, e.g. *John Doe Type 01 Lab*.
- For external clients : `<Institution name> - <ZAP first name> <ZAP last name> Type <Type nr> Lab`, e.g. *UZGent - Jane Doe Type 17 Lab*.
- For commercial clients: `<Company name> - <Lead PI first name> <Lead PI last name> Type <Type nr> Lab`, e.g. *FooBar - Tom Smith Type 17 Lab*.
