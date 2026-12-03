---
alias: add_account_codes
---

# Add Account Codes

---
Update the lab with the financial details needed for instrument scheduling and invoicing. At least one account code must be added because the CFMS requires every reservation to be linked to a valid billing reference before a user can book instruments.

> [!IMPORTANT]
> This step applies to **internal clients** only.
>
> CORE GIfMI does not currently process invoices for **external clients** in the CFMS. Instead, the FA will assign a dummy account code to your lab to track usage, and you must provide a valid Purchase Order before making any reservations.
>
> For more details on billing and financial requirements, see [Start a Study](https://gifmi.ugent.be/en/users/start-study#9-request-access-to-the-booking-system-cfms){:target="\_blank"}.

There are two ways to add account codes.

## Adding account codes

### Method 1: Using the form

![](../../../assets/img/pi_add_billing_information_1.png)

- Select the correct lab.
- Click on PI/Lab Admin > Lab > Billing Information.
- Set the desired account code option.
  **Tip**: set to *Specific account code for specific user* for maximal flexibility.
- Select *Internal* for *Lab Type*.
- Complete the following information (multiple rows allowed):
    - Name of the account (optional)
    - Expiration Date
    - WBS-element (for internal users)
    - Fund code, one of I, II, III, IV1, IV2, IX1, IX2, IX3, V
- Click on *Update*.
- The list of available account codes will be appended with the new account code(s).


#### Warnings

Warnings could occur during the insertion of the account codes. Mitigate the issue and retry.

![](../../../assets/img/pi_add_billing_information_1_error_1.png)
![](../../../assets/img/pi_add_billing_information_1_error_2.png)

### Method 2: Importing with a template

This method is easy for bulk import of account codes.

- Click the *Import from Excel* button
![](../../../assets/img/pi_add_billing_information_2.png)
- A Wizard will open. Complete the steps of the Wizard.

=== "Step 1: Start"
    
    ![](../../../assets/img/pi_add_billing_information_2a.png)

    - Click on *Start*.

=== "Step 2: Import"

    ![](../../../assets/img/pi_add_billing_information_2b.png)

    - Click on *Download Template*.
    - Complete the Excel template file.
    - Click on *Select* and select the completed template.
    - Click on *Next*.

=== "Step 3: Validate"

    ![](../../../assets/img/pi_add_billing_information_2c.png)

    - Check the detected account codes.
    - Click on *Next*.

=== "Step 4: Solve problems"

  
    - A warning message will be shown if there is an anomly found in the detected account codes.
    - Solve the issue e.g. changing parameters or disabling the account code in Step 3.
    - Click on *Next*.
    - The account code will be appended to the avialable account codes.

## Managing account codes

Account codes can easily be managed on the *Billing Information* tab.

  ![](../../../assets/img/pi_add_billing_information_manage.png)

- Select the correct lab.
- Click on PI/Lab Admin > Lab > Billing Information.
- Click on the red x icon to delete an account code from the list.
- Click on the pencil icon to edit the fields of the account. Click the green checkbox to confirm or the red checkbox to discard changes.
