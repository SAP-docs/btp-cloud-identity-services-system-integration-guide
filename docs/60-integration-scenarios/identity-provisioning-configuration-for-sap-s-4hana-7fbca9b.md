<!-- loio7fbca9bcb55e42babe8cf76b6bf77ce3 -->

# Identity Provisioning Configuration for SAP S/4HANA

Set up the systems for your provisioning scenario and run the provisioning jobs. Configurations for SAP S/4HANA are applicable for SAP S/4HANA Cloud, private edition.



<a name="loio7fbca9bcb55e42babe8cf76b6bf77ce3__prereq_th3_rkt_krb"/>

## Prerequisites

-   You've purchased an SAP cloud solution bundled with Identity Authentication and Identity Provisioning.

    The SAP S/4HANA on-premise edition is enabled as source, target, and proxy systems \(connectors\) in all Identity Provisioning bundle tenants.

-   You have installed the Cloud Connector in your corporate environment and have done the initial configuration.




<a name="loio7fbca9bcb55e42babe8cf76b6bf77ce3__steps_nkf_vfx_krb"/>

## Procedure

1.  Log on to the Identity Provisioning admin console with your administrator credentials.

2.  Set up the source and target systems for your provisioning scenario.

    For the purposes of this scenario, you need to add Identity Authentication as a source system and SAP AS ABAP and SAP S/4HANA as target systems in the Identity Provisioning UI.

    -   [Identity Authentication \(Source\)](https://help.sap.com/docs/cloud-identity-services/cloud-identity-services/source-identity-authentication?version=Cloud)

    -   [SAP Application Server ABAP \(Target\)](https://help.sap.com/docs/cloud-identity-services/cloud-identity-services/target-sap-application-server-abap?version=Cloud)

    -   [SAP S/4HANA On-Premise \(Target\)](https://help.sap.com/docs/cloud-identity-services/cloud-identity-services/target-sap-s-4hana-on-premise?version=Cloud)


3.  Run a provisioning job manually or set a time interval for scheduled jobs. For more information, see: [Start and Stop Provisioning Jobs](https://help.sap.com/docs/cloud-identity-services/cloud-identity-services/start-and-stop-provisioning-jobs?version=Cloud)

    > ### Note:  
    > This scenario requires that you first provision the Identity Authentication users to SAP AS ABAP and then to SAP S/4HANA.

4.  Monitor the provisioning job. For more information, see: [Monitor Provisioning Job Logs](https://help.sap.com/docs/cloud-identity-services/cloud-identity-services/monitor-provisioning-job-logs?version=Cloud)


