---
alias: review_invoices
---

# Review Invoices

---

An invoice consists of a list of transactions where each transaction represents a reservation slot of the core facility.

Invoices are generated at PI level. As a result, transactions of all lab members are combined into a single invoice.
It is not possible to split the invoice per user or account code.

Before approving an invoice, the PI or Lab Admin should review all transactions and contact the FA if any discrepancies are identified. Post-hoc corrections are difficult to make and should be avoided whenever possible.


## Listing the transactions
![](../../../assets/img/pi_invoice_transactions.png)

- [Open an invoice](open_invoices.md#finding-invoices) for review.
- Click on *Invoice Transactions*.
- All transactions belonging to the invoice are now listed in a table.
- From here, transactions can be approve and, if required, marked for reviews.
 found in the [Inbox](../functions/inbox.md).

The table contains the following columns:

- **Status**: individual status of the transaction
- **User**: lab member who made the reservation
- **Lab**: lab of the lab member who made the reservation
- **Account code**: account code on which the transaction will be billed.
- **Subject Line**: usually the GSB number
- **Service Type**: The session type for the reservation
- **Name**: instrument name
- **Date**: date when the reservations was made (not the date of the reservation!)
- **Description**: date of the reservation
- **Quantity**: duration of the reservation
- **Rate**: hourly rate for the reservation
- **Amount**: total amount of the reservation
- **Total**: total amount including discounts

## Reviewing transactions

>[!TIP]
> It is good practise to export the invoice to Excel by clicking *Export to Excel* at the bottom of the page.
> The exported file can than be reviewed by the lab member, allowing the PI to delegate verification.
> Based on feedback received, the PI can mark contested transactions for review.

![](../../../assets/img/pi_invoice_review.png)

- Select the transactions eligible for review by checking the boxes next to the transaction.
- Select to correct action, usually *Mark selected rows for review.*
- Write a message to motivate the review.
- Click on *Submit*.
- The Status of the invoice and these transactions will change to *In Review* and are marked red.
- The CFMS facility admin will receive a message and will review you request. Some conversation may be necessary to clarify the issues.
- After the review, the CFMS facility admin will either approve or reject the request. The status of the invoice and transactions will be updated accordingly.
