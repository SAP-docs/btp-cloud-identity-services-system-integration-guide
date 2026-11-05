<!-- loio50c08827d44a451eb1e24b63ff5ca66c -->

# SAP Field Service Management Integration Scenario

Integrating SAP Field Service Management with SAP Cloud Identity Services - Identity Authentication and Identity Provisioning enables user authentication to SAP Field Service Management and user synchronization between the cloud-based solution for resolving customer issues with end-to-end field service management and Identity Authentication.



<a name="loio50c08827d44a451eb1e24b63ff5ca66c__section_hyn_njh_g5b"/>

## Overview

Customers of SAP Field Service Management can use Identity Authentication and Identity Provisioning to automate the identity lifecycle and access management of SAP Field Service Management users.

Identity Authentication and Identity Provisioning play a key role in further integration between SAP Field Service Management and SAP Business Technology Platform applications, like SAP Task Center. They provide the option to generate and distribute or use your own Global User ID - the attribute that uniquely identifies a user across system landscape and serves as a prerequisite for the adoption of SAP Task Center.



<a name="loio50c08827d44a451eb1e24b63ff5ca66c__section_iv4_4jh_g5b"/>

## How to Use

After purchasing SAP Field Service Management and initiating tenant provisioning in SAP for Me, your organization receives an SAP Field Service Management bundle tenant, which includes SAP Cloud Identity Services—Identity Authentication and Identity Provisioning.

As part of the bundling, Identity Authentication and Identity Provisioning are preconfigured for the purchased solution. In the SAP Cloud Identity Services admin console, an OpenID Connect application is created and linked to SAP Field Service Management, where your users will log in. The trust relationship between Identity Authentication and SAP Field Service Management is also set up. Additionally, source and target provisioning systems are configured to manage the provisioning for both employees and external users. For more information, see [SAP Field Service Management Bundle](https://help.sap.com/docs/cloud-identity-services/cloud-identity-services/sap-field-service-management-bundle?version=Cloud).

You can review and, if necessary, edit the configurations.

1.  Check the integration between Identity Authentication and SAP Field Service Management.

    For more information, see: [OIDC Configuration for Field Service Management](https://help.sap.com/docs/SAP_FIELD_SERVICE_MANAGEMENT/fsm_federated_authentication/openid-connect.html) and [Example - OIDC setup with SAP IAS](https://help.sap.com/docs/SAP_FIELD_SERVICE_MANAGEMENT/fsm_federated_authentication/openid-connect-fsm-ias.html).

2.  Check the integration between Identity Provisioning and SAP Field Service Management and the distribution of the Global User ID attribute.

    For more information, see: [Leverage IPS Scenarios](https://help.sap.com/docs/SAP_FIELD_SERVICE_MANAGEMENT/fsm_federated_authentication/leverage-ips-scenarios.html).

    -   If your scenario involves the provisioning of **employee users**, in the SAP Cloud Identity Services admin console, Identity Authentication is preconfigured as a source system and SAP Field Service Management is preconfigured as a target system.

        For more information, see: [Identity Authentication \(Source\)](https://help.sap.com/docs/cloud-identity-services/cloud-identity-services/source-identity-authentication?version=Cloud) and [SAP Field Service Management \(Target\)](https://help.sap.com/docs/cloud-identity-services/cloud-identity-services/target-sap-field-service-management?version=Cloud).

        > ### Recommendation:  
        > If users need to be provisioned with the Global User Id attribute, ensure that the SAP Field Service Management write transformation includes the following mapping:
        > 
        > ```
        > {
        >    "sourcePath":"$['urn:ietf:params:scim:schemas:extension:sap:2.0:User']['userUuid']",
        >    "optional":true,
        >    "targetPath":"$['urn:ietf:params:scim:schemas:extension:sap:2.0:User']['userUuid']"
        > }
        > ```

    -   If your scenario involves the provisioning of **external users**, SAP Field Service Management in the SAP Cloud Identity Services admin console is preconfigured as a source system and Identity Authentication is preconfigured as a target system.

        For more information, see: [SAP Field Service Management \(Source\)](https://help.sap.com/docs/cloud-identity-services/cloud-identity-services/sap-field-service-management?version=Cloud) and [Identity Authentication \(Target\)](https://help.sap.com/docs/cloud-identity-services/cloud-identity-services/target-identity-authentication?version=Cloud).





<a name="loio50c08827d44a451eb1e24b63ff5ca66c__section_dw2_35v_42c"/>

## Results

As a result, the provisioned users should be able to login to SAP Field Service Management using single sign-on. If Identity Authentication is configured as the identity provider, the service is used for authentication. If Identity Authentication is configured to use a corporate IdP, the service acts as a proxy and delegates the authentication request to this corporate IdP.

