<!-- loio9603c334ea0f4b5a9c96b9f17e4c8bfc -->

# Provision Only Global User ID to Target Systems

The Global User ID is a required attribute for user identification and interaction with Joule, as well as for user correlation in SAP Task Center integrations.

This scenario is suitable for customers with existing landscapes that include applications like SAP Ariba, SAP Concur, and others, where users do not yet have a Global User ID. In this setup, only the Global User ID is provisioned from SAP Cloud Identity Services to the business applications using a PATCH operation, which prevents overwriting any other user attributes. In the target systems, users can only be updated - they cannot be created or deleted.

This scenario also applies to SAP AS ABAP systems. Unlike SCIM‑based systems such as SAP Ariba and SAP Concur, AS ABAP does not use SCIM PATCH. Instead, it supports a field‑level partial update mechanism that behaves similarly.



<a name="loio9603c334ea0f4b5a9c96b9f17e4c8bfc__section_qzx_n5k_wfc"/>

## Scenario 1: SAP Cloud Applications

Use this procedure to provision the Global User ID to SCIM-based SAP cloud applications, such as SAP Ariba and SAP Concur. SCIM-based systems are listed in [System Types](https://help.sap.com/docs/cloud-identity-services/cloud-identity-services/system-types#protocol) → *Protocol*.



### Prerequisites

-   Users exist in the user store of SAP Cloud Identity Services - the Identity Directory.

-   Users exist in the target systems but lack Global User IDs.

-   The target system supports patch operations.


Proceed as follows:

1.  Sign in to the administration console of SAP Cloud Identity Services and navigate to *Identity Provisioning* \> *Source Systems*.

2.  Choose *Add* to create a source system of type *Local Identity Directory*.

    For more information, see [Local Identity Directory](https://help.sap.com/docs/cloud-identity-services/cloud-identity-services/local-identity-directory?version=Cloud).

3.  Navigate to *Identity Provisioning* \> *Target Systems*.

4.  Choose *Add* to create a target system, for example *SAP Ariba Applications*, and link it to the *Local Identity Directory* source system on the *Details* tab.

    For more information, see [Target Systems](https://help.sap.com/docs/cloud-identity-services/cloud-identity-services/target-systems?version=Cloud) and refer to the system relevant to your scenario.

5.  Prepare the target system for updating the users with the Global User ID attribute, as follows:

    1.  Enable patch update. On the *Properties* tab, set the *<system\_prefix\>*`.support.patch.operation`=true.

        For more information, see [List of Properties](https://help.sap.com/docs/cloud-identity-services/cloud-identity-services/list-of-properties?version=Cloud).

    2.  Ensure conflict resolution. On the *Properties* tab, set the *<system\_prefix\>*`.user.unique.attribute`=*<unique\_attributes\>*.

        For more information, see [List of Properties](https://help.sap.com/docs/cloud-identity-services/cloud-identity-services/list-of-properties?version=Cloud).

    3.  Restrict operations to updates only. On the *Transformations* tab, add the `skipOperations` expression for create and delete under the user entity.

        For more information, see [Transformation Expressions](https://help.sap.com/docs/cloud-identity-services/cloud-identity-services/transformation-expressions?version=Cloud) → *skipOperations*.

        > ### Code Syntax:  
        > ```
        > {
        >    "user": {
        > 	"skipOperations": [
        > 		"create", "delete"
        > 	],
        > 	"mappings": [
        > 	  {
        > ```

    4.  Provision only the Global User ID. Keep all required attributes \(typically, `id`, `userName`, `emails`\) along with the mapping for the `userUuid` attribute, and remove the rest of the attribute mappings. This way only the Global User ID will be passed to the users.

        > ### Note:  
        > These transformations are snippets. Do not interpret them as complete transformations.

        > ### Code Syntax:  
        > ```
        > {
        >     "user": {
        >         "skipOperations": [
        >             "create",
        >             "delete"
        >         ],
        >         "mappings": [
        >             {
        >                 "targetPath": "$.id",
        >                 "sourceVariable": "entityIdTargetSystem"
        >             },
        >             {
        >                 "targetPath": "$.schemas",
        >                 "constant": [
        >                     "urn:ietf:params:scim:schemas:core:2.0:User",
        >                     "urn:ietf:params:scim:schemas:extension:sap:2.0:User"
        >                 ]
        >             },
        >             {
        >                 "sourcePath": "$.userName",
        >                 "targetPath": "$.userName"
        >             },
        >             {
        >                 "sourcePath": "$['urn:ietf:params:scim:schemas:extension:sap:2.0:User']['userUuid']",
        >                 "targetPath": "$['urn:ietf:params:scim:schemas:extension:sap:2.0:User']['userUuid']",
        >                 "optional": true
        >             }
        >         ]
        >     }
        > ```

        > ### Note:  
        > Be aware that the email attribute is required in some target systems, such as SAP Field Service Management, but optional in others, including SAP Ariba and SAP Concur. For systems where email is optional, you can safely exclude it from the user attribute mappings.
        > 
        > Always verify which attributes are required in the respective target system before adjusting its write transformation. For more information, refer to the default transformations of the systems listed under [Target Systems](https://help.sap.com/docs/cloud-identity-services/cloud-identity-services/target-systems).


6.  Run a provisioning job from the source system.

    For more information, see [Start and Stop Provisioning Jobs](https://help.sap.com/docs/cloud-identity-services/cloud-identity-services/start-and-stop-provisioning-jobs?version=Cloud).

7.  Verify that the users provisioned from the Identity Directory to SAP Ariba Applications have the Global User ID attribute.




<a name="loio9603c334ea0f4b5a9c96b9f17e4c8bfc__section_nf4_45k_wfc"/>

## Scenario 2: SAP AS ABAP Systems

Use this procedure to provision the Global User ID to SAP Application Server ABAP.



### Prerequisites

-   Users exist in the user store of SAP Cloud Identity Services - the Identity Directory.

-   Users exist in the SAP AS ABAP target system but lack Global User IDs.

-   You have applied the following SAP Note [3003462](https://me.sap.com/notes/3003462): *Interface enhancement for global user ID*.


Proceed as follows:

1.  Sign in to the administration console of SAP Cloud Identity Services and navigate to *Identity Provisioning* \> *Source Systems*.

2.  Choose *Add* to create a source system of type *Local Identity Directory*.

    For more information, see [Local Identity Directory](https://help.sap.com/docs/cloud-identity-services/cloud-identity-services/local-identity-directory?version=Cloud).

3.  Navigate to *Identity Provisioning* \> *Target Systems*.

4.  Choose *Add* to create the *SAP Application Server ABAP* target system, and link it to the *Local Identity Directory* source system on the *Details* tab.

    For more information, see [SAP Application Server ABAP](https://help.sap.com/docs/cloud-identity-services/cloud-identity-services/target-sap-application-server-abap?version=Cloud).

5.  Prepare the target system for updating the users with the Global User ID attribute, as follows:

    Restrict operations to updates only. On the *Transformations* tab, add the `skipOperations` expression for create and delete under the user entity. Keep the required `userName` attribute along with the mapping for the `userUuid` attribute, and remove the rest of the attribute mappings. This way only the Global User ID will be passed to the users.

    For more information, see [Transformation Expressions](https://help.sap.com/docs/cloud-identity-services/cloud-identity-services/transformation-expressions?version=Cloud) → *skipOperations*.

    > ### Note:  
    > These transformations are snippets. Do not interpret them as complete transformations.

    > ### Code Syntax:  
    > ```
    > {
    >     "user": {
    >         "condition":"(($.emails EMPTY true) || isValidEmail($.emails[0].value)) && (('%abap.role.prefix%' === 'null') || ($.groups[?(@.display =~ /%abap.role.prefix%.*/)] empty false))",
    >          "skipOperations":[
    >             "create",
    >             "delete"
    >          ],
    >          "mappings":[
    >             {
    >                "sourceVariable":"entityIdTargetSystem",
    >                "targetPath":"$.USERNAME"
    >             },
    >             {
    >                "sourcePath":"$.userName",
    >                "targetPath":"$.USERNAME"
    >             },
    >             {
    >                "sourcePath":"$['urn:ietf:params:scim:schemas:extension:sap:2.0:User']['userUuid']",
    >                "optional":true,
    >                "targetPath":"$.SAPUSER_UUID.SAP_UID"
    >             }
    >         ]
    >     }
    > ```

    > ### Note:  
    > The email attribute is not required in SAP AS ABAP, which is why you can exclude it from the user attribute mappings. As indicated in the condition, if the user has no email, the condition still evaluates to true.

6.  Run a provisioning job from the source system.

    For more information, see [Start and Stop Provisioning Jobs](https://help.sap.com/docs/cloud-identity-services/cloud-identity-services/start-and-stop-provisioning-jobs?version=Cloud).

7.  Verify that the users provisioned from the Identity Directory to SAP AS ABAP have the Global User ID attribute.

    Logon to your AS ABAP system, start transaction `SU01`, display a user and choose *Goto* \> *External User ID \(UID\)*. For more information, see SAP Note [3417994](https://me.sap.com/notes/3417994): *SU01: How to find the Global User ID \(SAPUSER\_UUID\) of a user?*

    > ### Example:  
    > **User Dona Moore in SAP Cloud Identity Services - Identity Directory**
    > 
    > ![](images/DonaMoore_UUID1_166285b.png)
    > 
    > **User Dona Moore in SAP AS ABAP** 
    > 
    > ![](images/Dona_Moore_UUID2_5467e84.png)




<a name="loio9603c334ea0f4b5a9c96b9f17e4c8bfc__section_kqz_45k_wfc"/>

## Next Steps

To ensure consistent and accurate user identification and correlation across systems, Joule and SAP Task Center integrations require the Global User ID to be included in the token issued by the identity provider.

For more information, see [Configure User Attributes for Joule from the Identity Directory](https://help.sap.com/docs/joule/integrating-joule-with-sap/configure-user-attributes-from-identity-directory?version=CLOUD) and [User Attributes](https://help.sap.com/docs/cloud-identity-services/cloud-identity-services/user-attributes).

