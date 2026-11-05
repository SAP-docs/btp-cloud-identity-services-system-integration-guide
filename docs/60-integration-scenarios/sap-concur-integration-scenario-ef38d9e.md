<!-- loioef38d9ee3f7544d882dc3f8de123ad3d -->

# SAP Concur Integration Scenario

Integrating SAP Concur with SAP Cloud Identity Services - Identity Authentication and Identity Provisioning enables user authentication to SAP Concur and user synchronization between the cloud-based travel and expense management solution and Identity Authentication.



<a name="loioef38d9ee3f7544d882dc3f8de123ad3d__section_o1z_m5f_tsb"/>

## Overview

Every person in your organization, who enters or approves expense claims, invoices or authorization requests is a user of SAP Concur. Customers of SAP Concur can use Identity Authentication and Identity Provisioning to automate the identity lifecycle and access management of those users for the cloud-based solution. Customers can integrate SAP Cloud Identity Services no matter whether the Concur instance is integrated with their own corporate identity provider or not.

> ### Restriction:  
> Identity Provisioning can provision core identity information into the SAP Concur solutions. The *Spend* profile information for the user must be updated using the SAP Concur APIs, or the SAP Concur user import. For more information, see [Core Identity Data](https://developer.concur.com/api-reference/profile/v4.1.identity.html#schema-) and [User Provisioning Service](https://developer.concur.com/api-reference/user-provisioning/v4.user-provisioning.html).

SAP Cloud Identity Services - Identity Authentication and Identity Provisioning, play a key role in further integration between SAP Concur and SAP BTP applications, like SAP Task Center. They provide the option to generate and distribute or use your own Global User ID - the attribute that uniquely identifies a user across system landscape and serves as a prerequisite for the adoption of SAP Task Center. For more information, see [Global User ID in Integration Scenarios](global-user-id-in-integration-scenarios-a04611d.md)



<a name="loioef38d9ee3f7544d882dc3f8de123ad3d__section_llr_syg_vzb"/>

## Prerequisites

-   New or existing Concur Expense, Concur Request, Concur Invoice, and/or Concur Travel & Expense customers that have at least one other SAP cloud solution.

-   Identity Authentication and Identity Provisioning tenants must be created or configured by SAP:

    1.  You need to check with your SAP Concur account team to determine if you are eligible for provisioning of a tenant with Identity Authentication and Identity Provisioning services.

    2.  If eligible, create a support case to initiate the provisioning of an SAP Cloud Identity Services tenant with Identity Authentication and Identity Provisioning services. For customers with an existing Identity Authentication and Identity Provisioning tenants, the tenants will be reused.

        > ### Note:  
        > You must create a case to set up Identity Authentication and Identity Provisioning tenant provisioning for your SAP Concur entity even if you already have existing Identity Authentication and Identity Provisioning tenants from other SAP solutions.

        To create a case, you can choose between creating an SAP for Me case \(recommended\) or an SAP Concur support case.

        Ensure your support case is directed correctly by using the following subject line in the short description: `Set up SAP Cloud Identity Services for Concur`.

        To help avoid delays due to clarification, please answer the following questions:

        -   Do you have any other SAP products? \(Please answer Yes or No.\)

        -   Are you currently using SAP Cloud Identity Services - Identity Authentication with existing SAP solutions, or is this a new setup for you?

        -   What is your customer number? You can find it on the SAP for Me portal. For help accessing the portal and locating your customer number, refer to [Access and Authorizations](https://support.sap.com/content/s4m/help/access.html) and [User Action Menu \(Profile\)](https://support.sap.com/content/s4m/help/features/profile.html).


        For more information about creating an SAP for Me case, see this SAP Note: [1296527](https://me.sap.com/notes/1296527) - How to create a support case \(contact SAP Product Support\) - SAP for Me. Use the Component = CON-INT-SSO-SD.

        For more information about creating an SAP Concur support case, see the *How to Navigate the SAP Concur Support Portal* section on the [SAP Concur Support](https://assets.concur.com/tech-pubs/SAP-Concur-Training-Library/GTM.htm) page for instructions on creating a support case. Use the Case Type = Single Sign On.



Once the prerequisites are completed, you can proceed to configure Identity Authentication as single sign-on \(SSO\) for SAP Concur and Identity Provisioning for SAP Concur as a target system from within the SAP Cloud Identity Services administration console, detailed in the *How to Use* section on this page.



<a name="loioef38d9ee3f7544d882dc3f8de123ad3d__section_qgg_p5f_tsb"/>

## How to Use

Your approach to using SAP Cloud Identity Services for authenticating and managing users in SAP Concur solutions relies on knowing which components are automated and which ones require manual configuration.

As of June 23, 2025, SAP Concur has automated its integration with Identity Authentication, enabling you to access the SAP Cloud Identity Services administration console within SAP Concur. This automation sets up the trust between Identity Authentication and SAP Concur. Once the trust is established, you can proceed with further configuration steps.

For more information, see [Overview](https://help.sap.com/docs/SAP_CONCUR/83c94f03f949423a8f76158375832747/1b9037b66caf1014a93a84cf28690f07.html?version=latest).

1.  Check the integration between Identity Authentication and SAP Concur.

    The following is a list of references to the Identity Authentication documentation that you can use if you need to configure the service manually:

    -   [Configure Applications](https://help.sap.com/docs/IDENTITY_AUTHENTICATION/6d6d63354d1242d185ab4830fc04feb1/61ad3b0796ca4f5bae706632a29b1418.html)

    -   [Configure Trust](https://help.sap.com/docs/IDENTITY_AUTHENTICATION/6d6d63354d1242d185ab4830fc04feb1/f96e4c5930a94d1ba117e05a3f3c30fc.html)

    -   [Configure Corporate Identity Providers](https://help.sap.com/docs/IDENTITY_AUTHENTICATION/6d6d63354d1242d185ab4830fc04feb1/19f3eca47db643b6aad448b5dc1075ad.html)


2.  Configure integration between Identity Provisioning and SAP Concur for user provisioning and distribution of SAP Global User ID.

    For more information, see SAP Concur documentation: [Configure an SAP Concur Entity as an IdP Target](https://help.sap.com/docs/SAP_CONCUR/83c94f03f949423a8f76158375832747/1b925e2f6caf10148b97b230c1b3e173.html?version=Latest).

    Create new users in Identity Authentication and provision them to SAP Concur. You can do this using any of the following options: self-register users, upload them from CSV files, provision them by Identity Provisioning from existing user stores, such as Microsoft AD, AS ABAP, SAP SuccessFactors. For more information, see:

    -   [User Management](https://help.sap.com/docs/IDENTITY_AUTHENTICATION/6d6d63354d1242d185ab4830fc04feb1/228428f9f476449cafd841a68d75b234.html?version=Cloud)

    -   [Identity Authentication \(Source\)](https://help.sap.com/docs/cloud-identity-services/cloud-identity-services/source-identity-authentication?version=Cloud)

    -   [SAP Concur \(Target\)](https://help.sap.com/docs/cloud-identity-services/cloud-identity-services/target-sap-concur?version=Cloud)


    Provision users from SAP Concur to Identity Authentication. Configure SAP Concur source system and Identity Authentication target system in the Identity Provisioning admin console and run or schedule a provisioning job. For more information, see:

    -   [SAP Concur \(Source\)](https://help.sap.com/docs/cloud-identity-services/cloud-identity-services/sap-concur?version=Cloud)

    -   [Identity Authentication \(Target\)](https://help.sap.com/docs/cloud-identity-services/cloud-identity-services/target-identity-authentication?version=Cloud)





<a name="loioef38d9ee3f7544d882dc3f8de123ad3d__section_pxd_plj_d1c"/>

## Tenant Lifecycle

Tenants of SAP Cloud Identity Services - Identity Authentication and Identity Provisioning go through different phases in their lifecycle. For more information about onboarding and offboarding, see [Tenant Lifecycle](https://help.sap.com/docs/cloud-identity-services/cloud-identity-services/tenant-lifecycle?version=Cloud).

**Related Information**  


[Scenario Setup](../40-scenario-setup/scenario-setup-ae9137c.md "When an SAP cloud solution bundles with SAP Cloud Identity Services, you are entitled to receive Identity Authentication and Identity Provisioning tenants without additional costs on the purchase of the corresponding SAP cloud solution's license. These Identity Authentication and Identity Provisioning tenants come preconfigured with the SAP cloud solution.")

