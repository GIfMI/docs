---
alias: reservations
---

# Reservations

---

## Make a reservation

This section describes in detail on how to make a reservation in the CFMS.

> [!WARNING]
> It is very important that all fields are filled in correctly as mistakes might have implications on administration and invoicing.
>
> Discuss with the PI/Lab Admin or LAA about the use of the correct lab and account code/PO number. This is internal matter that GIfMI has no involvement in.


#### 1. Navigate to the Instruments or My Instruments page

Access the generic [Instruments](../functions/instruments_page.md) page or the customized [My Favorite Instruments](../functions/myhomepage.md#1-my-favorite-instruments).
    Make sure the correct facility is selected.

#### 2. Request access to the instrument in necessary (optional)

If necessary, [filter](../functions/instruments_page.md#4-instrument-filter) the instruments.
If not done yet, [request access](../access/instrument_access.md) to the instrument.
A message will popup if you try to reserve an instrument without access.

![](../../../assets/img/reservation_create_noaccess.png)

#### 3. Select the calendar view

Select the desired [calender view](../functions/instruments_page.md#3-calendar-view).

#### 4. Navigate to the desired time slot

Select the desired time slot using the [time naviations controls](../functions/instruments_page.md#2-time-navigation).

![](../../../assets/img/reservation_create_calendar.png)

#### 5. Select the time slot

Click and drag on the calendar to select a time slot and click on the selected time slot or click on the day (month view).

![](../../../assets/img/reservation_create_drag.png)

If a time slot in the past was selected, a message is shown.

![](../../../assets/img/reservation_create_past.png)

#### 6. Complete the Reservation form

A registration form is shown. Some information is prefilled.
The fields marked with an asterisk * are mandatory.

![](../../../assets/img/reservation_create_01.png)

- **Subject**

    The Subject field is standard filled with the name of the user.

    ![](../../../assets/img/reservation_create_subject.png)

>[!NOTE]
> Prepend the name of the user with the GSB number in the format so it looks like `GSB 99.999 - Doe John`.
>Make sure to use the proper spaces and dash.
>This will make the GSB number visible in the calendar which is useful for the GIfMI Ops team.


- **Start end End time**

    The Start and End time reflect the selected time slot.

    ![](../../../assets/img/reservation_create_time.png)

    Modify the Start and End time fields if applicable using the date and time picker.

    ![](../../../assets/img/reservation_create_time_datetime.png)

- **Add-on Instruments**

    Skip for now

- **Project/Membership**

    Skip for now

- **Lab**

    Select the appropriate lab using the dropdown box.

    ![](../../../assets/img/reservation_create_lab.png)

    The user can set the selected lab as the default lab, similar to the settings in [My Labs](../functions/myhomepage.md#my-labs).
    Click on *Set as default*.

    ![](../../../assets/img/reservation_create_lab_default.png)

- **Account Code / PO Number**
  
    Depending on the type of lab, the label is different. For labs ranging from Type 01 to Type 16, this will be *Account Code*.
    For labs ranging from Type 17 to Type 32, this will be *PO Number*.
    The account codes/PO numbers in the list depend on the selected lab.

    Select the appropriate code using the dropdown box. When the a correct account is selected a mark *Valid* is shown.
    Contact the PI/LAA if the label is *Invalid*.

    ![](../../../assets/img/reservation_create_account.png)

- **Session Type**

    Select the correct session type using the dropdown box, see [Session Types](../../getting_started/basic_concepts.md#session-types).
    Contact the GIfMI Ops team to know the session type of your study.

    The available session types depend on the lab type.

    ![](../../../assets/img/reservation_create_session_select2.png)

- **Special Instructions**

    For now, this field should contain the GSB number as described earlier in the format `GSB 99.999`. The dual entry of the GSB number is required until a technical issue on the side of the developer is resolved.

    Other text may be entered from the second line one. This will however not be checked regularly by the {{ abbr.opsteam }}. An example of useful text is the subject ID or the short name of the study.

    ![](../../../assets/img/reservation_create_instructions.png)

- **Recurrence**

    It is possible to make recurring reservations by clicking the checkbox and entering the recurrence conditions.
    However, the use of recurrence for standard users is not recommended and is mainly reserved for the GIfMI Ops team.

    ![](../../../assets/img/reservation_create_recurrence.png)

#### 7. Confirm your reservation

Click the *Submit* button to confirm you reservation.

A confirmation message box will pop up with the total usage fee of the reservation.
Confirm or cancel the reservation.

![](../../../assets/img/reservation_create_confirm.png)

The reservation will be visible in the calendar.

![](../../../assets/img/reservation_create_reserved.png)

## Change a reservation

Changing a reservation is similar to making a reservation.

- Navigate to the reservation to be changed and click on the reservation.
- The Edit reservation form pops up, prefilled with the previously entered details.
- Make changes as required, similar to the [reservation form](reservations.md#6-complete-the-reservation-form) and save.

The time slot of the reservation can easily be changed by dragging the horizontal lines at the top or bottom of the reservation.
A confirmation message box with the updated usage fee is shown as described previously.

![](../../../assets/img/reservation_create_change.png)

## Copy a reservation

A reservation can be copied. This avoids entering the same information multiple times.

- Open the [Edit reservation form](reservations.md#change-a-reservation).
- Tick the checkbox at the top of the form.

    ![](../../../assets/img/reservation_copy.png)

- Make changes to the time. A warning is shown if the new time slot overlaps with the old time slot.

    ![](../../../assets/img/reservation_copy_fail.png)  

## View a reservation

It can be useful to view detailed information on the reservation of another user.

- Navigate to the reservation to be viewed.
- Click on the white question mark icon :octicons-question-16: at the top-right of the reservation.
- The reservation details will be shown.

![](../../../assets/img/reservation_view.png)

## Waitlisting

One can enroll on a waitlist if an instrument has already been reserved at a specific time.

- Navigate to the reservation for waitlisting and click on the reservation.
- The waitlisting form pops up, which is very similar to the [registration form](reservations.md#6-complete-the-reservation-form).
- Complete the form similar to the reservation form.
- A notification will be sent if the reservation time becomes available.

![](../../../assets/img/reservation_create_waitlist.png)

## Manage reservations

Reservations can easily be managed on the [My Reservations](../functions/myhomepage.md#3-my-reservations) page.

![](../../../assets/img/reservation_myreservations.png)

Alternatively, the reservations can be listed on the [My Dashboard](../functions/myhomepage.md#9-my-dashboard) page in the *My Reservations* section.

![](../../../assets/img/reservation_mydashboard.png)

Both tools allow to:

- Show reservation details by clicking on the instrument.
  
    ![](../../../assets/img/reservation_details.png)

- Export the list of reservations in several formats

The [My Reservations](../functions/myhomepage.md#3-my-reservations) page additionally allows to

- Report an issue by clicking the bug icon as described in the [Report an issue](../functions/instruments_page.md#request-instrument-issue) section.
- Delete a reservation by clicking the red bucket icon as described in the [Delete a reservation](reservations.md#delete-a-reservation) section.

## Delete a reservation

A reservation can be delete in two ways:

1. On the [[myhomepage#3-my-reservations|My Reservations]] page by clicking the red bucket icon.
2. On the [[instruments_page#3-calendar-view|Calendar]].

    1. Navigate to the reservation using the [[instruments_page#2-time-navigation|time navigation controls]].
    2. Hover on the reservation to be deleted. Click on the black cross appearing in the top right corner.

        ![](../../../assets/img/reservation_delete.png)

Either way, confirm the removal of the reservation.

![](../../../assets/img/reservation_delete_confirm.png)

>[!WARNING]
> Deleting or changing only applies to the currently selected instruments. Check if reservations of other instruments also need to be deleted or changed.
> Failing to do so will lead to unnecessary unused time slots.

