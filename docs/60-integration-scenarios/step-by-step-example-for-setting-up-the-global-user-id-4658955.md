<!-- loio4658955efb8249c6b8ec1b046af60847 -->

# Step-by-Step Example for Setting Up the Global User ID

When configuring the Global User ID attribute, for example in SAP Task Center integration scenarios, determine which system owns the attribute and define its format before provisioning it across your landscape.

-   Identity Directory

    If the user store of SAP Cloud Identity Services owns the attribute, the Global User ID is automatically generated in UUID format for every newly created or provisioned user.

-   Your corporate identity provider \(IdP\)

    If your corporate identity provider owns the attribute, you can choose which unique user attribute to distribute to the Identity Directory and map to the Global User ID. The email format is not accepted for this attribute.

    For more information, see *Main Characteristics* in [Global User ID in Integration Scenarios](global-user-id-in-integration-scenarios-a04611d.md).


> ### Remember:  
> Once you determine which system owns the attribute and define its format, proceed with distributing the Global User ID from the Identity Directory to the business applications. The Global User ID must be consistently distributed across all systems in the scenario, with each system accepting the value in the same supported format.



<a name="loio4658955efb8249c6b8ec1b046af60847__section_zdr_bng_s2c"/>

## Scenario

This scenario demonstrates the end-to-end provisioning of the Global User ID as a configurable user attribute and its mapping to the `user_uuid` claim in the token issued by Identity Authentication.

The unique identifier in Microsoft Entra ID - the `Object ID` - is distributed from Microsoft Entra ID \(acting as the corporate IdP\) to SAP Cloud Identity Services, which serves as the proxy IdP. The `Object ID` is mapped to the `Global User ID` and then pushed to SAP Field Service Management, configured as a target system in Identity Provisioning.

![](images/MS_SCI_FSM_739d161.png)

Assume that trust has been established among the integrated systems, as follows:

-   SAP Cloud Identity Services is configured as the trusted identity provider for the SAP BTP sub-account for SAP Task Center.

    For more information, see [Establish Trust and Federation Between SAP Authorization and Trust Management Service and SAP Cloud Identity Services](https://help.sap.com/docs/btp/sap-business-technology-platform/establish-trust-and-federation-between-uaa-and-identity-authentication?version=Cloud).

-   Trust is established between SAP Cloud Identity Services and the corporate identity provider Microsoft Entra ID. Additionally, the corporate identity provider is defined as the default IdP for the application representing the BTP sub-account for SAP Task Center.

    For more information, see [Configure Trust with OpenID Connect Corporate Identity Provider](https://help.sap.com/docs/cloud-identity-services/cloud-identity-services/corp-idp-configure-trust-with-openid-connect-corporate-identity-provider?version=Cloud) and [Choose a Corporate Identity Provider as Default](https://help.sap.com/docs/cloud-identity-services/cloud-identity-services/choose-corporate-identity-provider-as-default?version=Cloud).

-   Trust is established between SAP Cloud Identity Services and SAP Field Service Management.

    For more information, see [Field Service Management - Federated Authentication](https://help.sap.com/docs/SAP_FIELD_SERVICE_MANAGEMENT/fsm_federated_authentication/federated-authentication.html).


Assume that a user named John Smith exists in Microsoft Entra ID with a corresponding `Object ID`.

![](images/MSEntraID_eab5ed4.png)



<a name="loio4658955efb8249c6b8ec1b046af60847__section_jgw_w4g_s2c"/>

## Procedure

You can now proceed with the user provisioning.

1.  Sign in to the administration console of SAP Cloud Identity Services and navigate to *Identity Provisioning* \> *Source Systems*.

2.  Add *Microsoft Entra ID* as a source system, and open the *Properties* tab to configure communication settings.

    For more information, see [Microsoft Entra ID](https://help.sap.com/docs/cloud-identity-services/cloud-identity-services/microsoft-entra-id).

3.  Open the *Transformations* tab, choose *Edit* and provide the following attribute mapping:

    ```
    {
       "sourcePath":"$.id",
       "optional":true,
       "targetPath":"$['urn:ietf:params:scim:schemas:extension:sap:2.0:User']['userUuid']"
    },
    
    ```

    This ensures that the `Object ID` user identifier in Microsoft Entra ID source system is read and passed to the Global User ID in the internal representation of the transformations.

4.  Add *Local Identity Directory* as a target system and connect it to the Microsoft Entra ID source system under the *Details* tab.

    For more information, see [Local Identity Directory](https://help.sap.com/docs/cloud-identity-services/cloud-identity-services/target-local-identity-directory).

5.  Open the *Transformations* tab, choose *Edit* and provide the following attribute mapping:

    ```
    {
       "sourcePath":"$['urn:ietf:params:scim:schemas:extension:sap:2.0:User']['userUuid']",
       "targetPath":"$['urn:ietf:params:scim:schemas:extension:sap:2.0:User']['userUuid']",
       "optional":true
    },
    
    ```

    This ensures that the Global User ID is passed from the internal representation of the transformations to the target Identity Directory.

6.  Run a provisioning job from the source system and ensure that users from Microsoft Entra ID are correctly provisioned to the Identity Directory, with their unique IDs populated in the Global User ID field.

    The attribute value is visible in the SAP Cloud Identity Services admin console for the user entity under *User Management* \> **<user\>** \> *Details* \> *Personal Information* \> *Global User ID*.

    ![](images/SCI_IDDS_f1407f3.png)

7.  Now add *Local Identity Directory* as the source system to provision your users to the SAP Field Service Management.

    For more information, see [Local Identity Directory](https://help.sap.com/docs/cloud-identity-services/cloud-identity-services/local-identity-directory).

8.  Add *SAP Field Service Management* as a target system and connect it to the Local Identity Directory source system under the *Details* tab.

    For more information, see [SAP Field Service Management](https://help.sap.com/docs/cloud-identity-services/cloud-identity-services/target-sap-field-service-management).

    > ### Note:  
    > If you need to provision users to SAP S/4HANA, for example, you can use Identity Provisioning and the on-premise SAP Identity Management. Each option has specific requirements:
    > 
    > -   Identity Provisioning requires that you first provision the users from the Local Identity Directory to the SAP AS ABAP and then replicate them to SAP S/4HANA, as the Global User ID attribute mapping is handled in the default transformation of SAP AS ABAP.
    > 
    > -   SAP Identity Management requires that you always run the `ABAP` or the `Business Suite` initial load job before the `SAP S/4HANA` initial load job. Thus, when you load the users from Identity Authentication and assign them the `AS ABAP` and the `SAP S/4HANA` account privileges in SAP Identity Management, they're provisioned with their Global User ID to SAP S/4HANA.

9.  Run a provisioning job from the source system and ensure that users from the Identity Directory are correctly provisioned to the SAP Field Service Management, with their unique IDs populated in the Global User ID field.

    The attribute value is visible in the SAP Field Service Management admin console for the user entity under *Users* \> **<user\>** \> *Global User ID*.

    ![](images/FSM_068e181.png)




<a name="loio4658955efb8249c6b8ec1b046af60847__section_owy_4hb_t2c"/>

## Next Step

To correlate the logged-in users with their tasks, SAP Task Center uses the Global User ID from the *user\_uuid* claim in the token provided by Identity Authentication.

![](images/Self_Defined_Attributes_1340bf9.png)

Ensure the Identity Directory is set as the source of the Global User ID, as illustrated above.

Claims in the token \(or assertion attributes in SAML\) are defined in the application representing the SAP BTP subaccount for SAP Task Center under: *Trust* \> *Single Sign-On* \> *Attributes* \> *Self-defined Attributes*.

For more information, see [User Attributes](https://help.sap.com/docs/cloud-identity-services/cloud-identity-services/user-attributes?version=Cloud).

