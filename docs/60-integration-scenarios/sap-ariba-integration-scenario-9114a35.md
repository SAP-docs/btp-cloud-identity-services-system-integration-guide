<!-- loio9114a3590c1a4f8f8de926f18add29f1 -->

# SAP Ariba Integration Scenario

Integrating SAP Ariba with SAP Cloud Identity Services - Identity Authentication and Identity Provisioning enables user authentication to SAP Ariba and user synchronization between the cloud-based procurement and supply chain solution and Identity Authentication.



<a name="loio9114a3590c1a4f8f8de926f18add29f1__section_hyn_njh_g5b"/>

## Overview

Customers of SAP Ariba can use Identity Authentication and Identity Provisioning to automate the identity lifecycle and access management of SAP Ariba users.

Identity Authentication and Identity Provisioning play a key role in further integration between SAP Ariba and SAP Business Technology Platform applications, like SAP Task Center. They provide the option to generate and distribute or use your own Global User ID - the attribute that uniquely identifies a user across system landscape and serves as a prerequisite for the adoption of SAP Task Center. For more information, see:

-   [Global User ID in Integration Scenarios](global-user-id-in-integration-scenarios-a04611d.md)

-   [User authentication and single sign-on using the SAP Cloud Identity Services – Identity Authentication service](https://help.sap.com/docs/ARIBA_PROCUREMENT/e10ed2159560487bb36d1ae89a6e293a/0d87d5f302c34590a9bb2d83cf22b9b7.html)




<a name="loio9114a3590c1a4f8f8de926f18add29f1__section_iv4_4jh_g5b"/>

## How to Use

Since May 2025, SAP Ariba has automated its integration with SAP Cloud Identity Services. This allows you to configure authentication to SAP Ariba with SAP Cloud Identity Services by using the Intelligent Configuration Manager workspace in your SAP Ariba site. If your company is not using SAP Cloud Identity Services and no tenants exist, a new one is provisioned when you configure authentication in the Intelligent Configuration Manager. An initial administrator is created using the S-user ID you provided, and this administrator receives an activation email.

For more information, see [Configure Authentication with SAP Cloud Identity Services for SAP Ariba Solutions in Intelligent Configuration Manager](https://help.sap.com/docs/ariba/88ea813a3d0f42878f90775648ed03ca/97dba9c29d1b442ba893842f56708994.html?locale=en-US).

This automation prepares the trust configuration between Identity Authentication and SAP Ariba. It also preconfigures Identity Authentication version 2 as the source system and SAP Ariba Applications as the target system to ensure user account synchronization.

For more information, see:

-   [Activating Authentication without Existing SAP Cloud Identity Services Tenants](https://help.sap.com/docs/ariba/88ea813a3d0f42878f90775648ed03ca/566553f7b9e84508bd8baa2ca1ed4f7a.html?locale=en-US)
-   [Activating Authentication with Existing SAP Cloud Identity Services Tenants](https://help.sap.com/docs/ariba/88ea813a3d0f42878f90775648ed03ca/d27ee34194994dcb9bd30983c310f9a5.html?locale=en-US)

> ### Note:  
> The following procedure is not applicable for SAP Business Network \(formerly known as SAP Ariba Network\), which has its own dedicated connector in Identity Provisioning.

You can customize the preconfigured authentication and user provisioning setup based on your requirements. The following is a list of references to the Identity Authentication and Identity Provisioning documentation.

1.  Configure the integration between Identity Authentication and SAP Ariba.

    -   [Configure Applications](https://help.sap.com/docs/IDENTITY_AUTHENTICATION/6d6d63354d1242d185ab4830fc04feb1/61ad3b0796ca4f5bae706632a29b1418.html)

    -   [Configure Trust](https://help.sap.com/docs/IDENTITY_AUTHENTICATION/6d6d63354d1242d185ab4830fc04feb1/f96e4c5930a94d1ba117e05a3f3c30fc.html)

    -   [Configure Corporate Identity Providers](https://help.sap.com/docs/IDENTITY_AUTHENTICATION/6d6d63354d1242d185ab4830fc04feb1/19f3eca47db643b6aad448b5dc1075ad.html)


    You can also refer to the [Configuring Trust with IAS and SAP Ariba: Step by Step Instructions](https://blogs.sap.com/2022/02/01/configuring-trust-with-ias-and-sap-ariba-step-by-step-instructions/) blog post.

2.  Configure user provisioning and distribution of SAP Global User ID. You have the following options:

    -   Use Identity Provisioning.

        > ### Note:  
        > The SAP Ariba Applications source and target systems consume SCIM 2.0 API provided by the cloud-based procurement and supply chain solution. For more information about the SAP Ariba SCIM API scope of support, see [SAP Ariba SCIM API](https://help.sap.com/docs/ARIBA_APIS_CDC/32f7a26e878a49509192814228bf4499/21cd220f389c42b69991d784cc00ca4f.html).

        Typical scenario for new SAP Ariba customers \(greenfield scenario\) - Create new users in Identity Authentication and provision them to SAP Ariba. You can do this using any of the following options: self-register users, upload them from CSV files, provision them by Identity Provisioning from existing user stores, such as Microsoft AD, AS ABAP, SAP SuccessFactors. For more information, see:

        -   [User Management](https://help.sap.com/docs/IDENTITY_AUTHENTICATION/6d6d63354d1242d185ab4830fc04feb1/228428f9f476449cafd841a68d75b234.html?version=Cloud)

        -   [Identity Authentication \(Target\)](https://help.sap.com/docs/cloud-identity-services/cloud-identity-services/target-identity-authentication?version=Cloud)

        -   [Identity Authentication \(Source\)](https://help.sap.com/docs/cloud-identity-services/cloud-identity-services/source-identity-authentication?version=Cloud)

        -   [SAP Ariba Applications \(Target\)](https://help.sap.com/docs/cloud-identity-services/cloud-identity-services/target-sap-ariba-applications?version=Cloud)


        Typical scenario for existing SAP Ariba customers \(brownfield scenario\) - Provision users from SAP Ariba to Identity Authentication. Configure SAP Ariba Applications source system and Identity Authentication target system in the Identity Provisioning admin console and run or schedule a provisioning job. For more information, see:

        -   [SAP Ariba Applications \(Source\)](https://help.sap.com/docs/cloud-identity-services/cloud-identity-services/sap-ariba-applications?version=Cloud)

        -   [Identity Authentication \(Target\)](https://help.sap.com/docs/cloud-identity-services/cloud-identity-services/target-identity-authentication?version=Cloud)


    -   Use existing SAP Ariba APIs.

        -   [SCIM API for User and Group Master Data](https://api.sap.com/api/mds/overview)
        -   Provision users by using OData API and file upload.




As a result, the provisioned users should be able to login to SAP Ariba using single sign-on. If Identity Authentication is configured as the identity provider, the service is used for authentication. If Identity Authentication is configured to use a corporate IdP, the service acts as a proxy and delegates the authentication request to this corporate IdP.

