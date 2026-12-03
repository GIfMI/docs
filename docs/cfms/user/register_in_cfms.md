---
alias: user_registration
---

# Register in the CFMS

---

Every user of the CFMS must have an account in the CFMS. This page describes the procedure to do this.
After registration, the CFMS is accessible at {{ cfms.url_link }}{:target="\_blank"}.

## Internal users

Users with an UGent account do not need specific registration as the CFMS is using [Federated Single Sign-On](https://helpdesk.ugent.be/account/en/fssintro.php){:target="\_blank"} of UGent.
This means that the standard Multi Factor Authentication scheme will be used when logging in to the CFMS.

1. Navigate to the [CFMS login page](https://cfms.ugent.be/login){:target="\_blank"}.
1. Use your UGent credentials to sign in.

    ![](../../../assets/img/register_sign_in_int.png)


## External users
External users will need to register for a UGent Welcome Account. This is a one-time process. Upon completion, one can directly login to the CFMS using the UGent Welcome Account credentials.

1. Navigate to the [CFMS login page](https://cfms.ugent.be/login){:target="\_blank"}.
1. Click on *Create one!*.

    ![](../../../assets/img/register_sign_in_ext.png)

1. Select the email domain to create a UGent Welcome Account.
 
    One can choose between *Sign up with email* or *Sign up with Google*.

    ![](../../../assets/img/register_email_domain.png)

1. Confirm the creation of the UGent Welcome Account by clicking on *Yes, continue*.

    ![](../../../assets/img/register_confirm.png)

1. After registration, an account activation mail will be sent to the specified email address. Click on the registration link in the activation mail.

1. Navigate to CFMS at {{ cfms.url_link }}{:target="\_blank"}.

## New user registration process

At first login, both for internal and external users, the [User Wizard](functions/user_wizard.md) will be started automatically. This wizard will guide you through the process of setting up your profile and requesting access to facilities, labs and instruments.

![](../../../assets/img/register_user_wizard.png)

<!--
If your external organization is not yet a client of a UGent Core Facility, a corresponding CFMS lab account must be set up first before any new external users can be added to it. To request both a new external lab account and external user access, please email [cfms@ugent.be](mailto:cfms@ugent.be) and specify which UGent Core Facility you need access to.
-->
