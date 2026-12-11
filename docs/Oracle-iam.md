# Oracle Fusion for Docusign IAM

Learn how to connect Oracle Fusion Cloud Procurement with Docusign, retrieve business information, write back supported records and store signed documents as attachments.

## Overview

The Oracle Fusion Extension for Docusign, developed by **ePillars Systems LLC**, integrates Oracle Fusion Cloud Procurement with Docusign eSignature and Maestro workflows.

| Business object | Capabilities |
| --- | --- |
| Purchase Orders | Read and search purchase orders; create and update eligible draft purchase orders; upload attachments. |
| Suppliers | Read and search suppliers; create and update supported supplier records; upload attachments. |

Operations depend on Oracle permissions, metadata, record status and business rules. Creation and update capabilities must be validated for the intended environment before production use.


## How to Install and Configure

### Step 1: Locate the Oracle Integration App in Docusign App Center

In your Docusign account, navigate to **App Center** and search for **Oracle Integration** by ePillars Systems LLC.

Follow the available installation or partner-assisted onboarding instructions.

### Step 2: Connect Your Oracle Fusion Account

1. Open the Oracle Integration app from Docusign App Center.
2. Click **Connect Account**.
3. Review the authorization information and click **Install and Authorize**, where applicable.

### Step 3: Choose the Connection Type

Select the connection type that meets your organization's requirements.

<img src="oracleasset/09-connection-visibility.png" width="700" alt="Choose Private or Shared Oracle Fusion connection">

- **Private:** The connection is intended for the individual user.
- **Shared:** The connection can be shared with authorized users according to Docusign connection-sharing settings.

Choose **Private** or **Shared**, then click **Next**.

### Step 4: Name Your Oracle Fusion Connection

Enter a meaningful name to identify the Oracle Fusion connection.

<img src="oracleasset/10-connection-name.png" width="700" alt="Name the Oracle Fusion connection">

For example, `Oracle Fusion Production` or `Oracle Fusion Test Environment`.

Click **Log In** to continue.

### Step 5: Enter Your Oracle Fusion Connection Details

The Oracle Fusion connection page will appear.

<img src="oracleasset/11-oracle-login.png" width="450" alt="Oracle Fusion connection login screen">

Enter the following information:

- **Connection Name:** A meaningful name to identify your Oracle Fusion connection.
- **Oracle Fusion URL:** Your Oracle Fusion environment base URL, for example, `https://your-instance.oraclecloud.com`.
- **Username:** Your Oracle Fusion user account.
- **Password:** The password associated with your Oracle Fusion account.

Enter only the Oracle Fusion HTTPS base URL. Do not include the REST API path or query parameters.

Click **Continue**. The application securely validates the supplied credentials before proceeding to authorization.

### Step 6: Grant User Consent

After successful credential validation, the **Authorize Connection** page appears.

<img src="oracleasset/12-oracle-consent.png" width="500" alt="Oracle Fusion authorization consent screen">

Review the displayed connection information(Mandatory):

- Connection Name
- Oracle Fusion Environment
- Oracle Fusion Username
- Requested integration access

The requested access allows the Docusign Extension App to read, create and update supported Oracle Fusion records and upload documents according to the configured integration permissions.

Click **Allow Access** to authorize the connection.

After successful authorization, Docusign completes the connection process.

If you do not wish to authorize the connection, click **Cancel**. No new Oracle Fusion connection will be created.

## How to Use the App

Open Docusign Maestro Workflow Builder, select your workflow and click **Add Step**. Choose the appropriate Oracle Integration action.

## 1. Read Data from Oracle Fusion

Use **Read from Oracle Integration** to retrieve business information for subsequent workflow steps.

### Step 1: Where will you read from?

1. Select your configured connection.
2. Under **Oracle Integration object**, select **Purchase Orders** or **Suppliers**.
3. Continue to the field selection section.

<img src="oracleasset/01-read-object.png" width="500" alt="Select Purchase Orders or Suppliers in Read from Oracle Integration">

### Step 2: Which fields would you like to read?

1. Click **Add or Remove Fields**.
2. Select the fields required by later workflow steps. Include `POHeaderId` for Purchase Orders or `SupplierId` for Suppliers when a later update or attachment operation needs the record identifier.
3. Confirm the selection and click **Next**.

<img src="oracleasset/02-read-fields.png" width="500" alt="Purchase Order field selection showing POHeaderId">

Example fields (availability depends on Oracle metadata):

| Purchase Orders | Suppliers |
| --- | --- |
| POHeaderId | SupplierId |
| OrderNumber | SupplierNumber |
| Supplier | Supplier |
| CreationDate | TaxRegistrationCountry |
| SupplierSite | TaxpayerCountry |

### Step 3: Which records are you reading from?

1. Select the **Oracle Integration field** to search.
2. Select **Equal to** or another operator if enabled for the app.
3. Under **Workflow field**, map the corresponding workflow variable.
4. Click **Done**. Use **AND** or **OR** to combine conditions where appropriate.
5. Choose the number of records to return and click **Apply**.

<img src="oracleasset/03-read-rule.png" width="500" alt="Purchase Order search by Supplier name and multiple-record selection">

| Record selection | Behavior |
| --- | --- |
| A single record | Returns the first matching record. It does not guarantee that the matching rule is unique. |
| Multiple records | Returns up to five matching records in the displayed Maestro configuration. Access them using indexed workflow variables. |

**Example — Purchase Orders:** Select Purchase Orders, match `Supplier` to the Supplier Name workflow variable and choose Multiple records to retrieve up to five matching purchase orders. For a specific purchase order, use its internal identifier or a sufficiently specific business reference.

**Example — Suppliers:** Select Suppliers, match `SupplierNumber` to the Supplier Number workflow variable and retain `SupplierId` for later operations.

Use **preview this step** to check the result before publishing the workflow.

## 2. Create Records in Oracle Fusion

### Step 1: Where will you write to?

1. Add **Writeback to Oracle Integration**.
2. Select the connection and business object.
3. Under **Write settings**, select **Create**, where available.
4. Click **Next**.

<img src="oracleasset/04-writeback-settings.png" width="500" alt="Writeback settings showing Update or Create, Update and Create; Update selected in example">

### Step 2: Which fields are you writing to?

Click **Add or Remove Fields**, select the supported creation fields and map fixed values or workflow variables. Supply all mandatory values required by Oracle and click **Apply** after completing the configuration.

Purchase Order creation targets the draft purchase order resource. It does not submit or approve a purchase order. Supplier creation is subject to Oracle registration requirements and duplicate checks; it does not automatically create sites, addresses or contacts.

## 3. Update Existing Oracle Fusion Records

### Step 1: Select the destination

Add **Writeback to Oracle Integration**, choose your connection and Purchase Orders or Suppliers, select **Update** and click **Next**.

### Step 2: Which fields are you writing to?

Click **Add or Remove Fields** and select the fields to modify. Map the new values using the available controls, then click **Next**.

<img src="oracleasset/05-writeback-fields.png" width="500" alt="Purchase Order update field mapping with required field indicators">

The screenshot shows examples including Order, Procurement BU, Buyer and SupplierId. Asterisks indicate fields marked required by the displayed configuration. Actual field editability and required values depend on metadata and the operation. Do not change unrelated fields merely to satisfy a form; contact support if mandatory fields prevent a valid partial update.

### Step 3: Which record are you writing to?

1. Select the unique identifier field.
2. Set **Operator** to **Equal to**.
3. Map the identifier returned by the earlier Read step under **Workflow field**.
4. Click **Done**, then **Apply**.

<img src="oracleasset/06-writeback-rule.png" width="500" alt="Writeback matching rule before selecting the identifier">

| Business object | Matching field | Workflow value |
| --- | --- | --- |
| Purchase Orders | POHeaderId | POHeaderId from Read step |
| Suppliers | SupplierId | SupplierId from Read step |

Use a unique identifier to avoid updating the wrong record. The screenshot illustrates the configuration screen, not a completed update.

### Update or Create

Workflow Builder also displays **Update or Create**. This option is intended to update a matching record or create one if no match exists. Its end-to-end behavior has not yet been confirmed for both objects; use only after validating the matching rule, creation requirements and runtime behavior. Avoid using it with broad matching conditions.

## 4. Store Signed Documents in Oracle Fusion

Use **Oracle Fusion File Output** to upload a document as an attachment to an existing Oracle record.

### Step 1: What are you storing?

Select a file or envelope available from an earlier workflow step. For signed documents, ensure signing has completed. The supplied example uses a **combined PDF with a Certificate of Completion**. Continue to the destination section.

### Step 2: Where are you storing it?

1. Select your Oracle connection.
2. Under **Select record**, map the internal identifier from the Read step.
3. Under **Object**, choose the matching object.
4. Click **Next**.

<img src="oracleasset/07-file-output-location.png" width="500" alt="File Output destination with purchaseOrders and POHeaderId selected">

| Destination object | Select record |
| --- | --- |
| purchaseOrders | POHeaderId |
| suppliers | SupplierId |

### Step 3: What will you call it?

1. Use **Add Variable** and **Add Text** to build the file name.
2. Review **Object ID** and **File path** to confirm the destination.
3. Click **Apply**.

<img src="oracleasset/08-file-output-name.png" width="500" alt="File Output custom file name controls and destination review">

Example names: `PO_10001_Signed_Agreement.pdf` or `Supplier_100073_Signed_Contract.pdf`.

The action uploads the selected file as an attachment. It does not replace the underlying Oracle record or automatically approve it.

## Important Information and Limitations

### Purchase Order lifecycle

Purchase Orders are presented as one business object. Internally, the integration uses `purchaseOrders` for read/search and `draftPurchaseOrders` for create, update and attachment upload. The corresponding draft must exist and be eligible for the operation. Approved or otherwise restricted orders may require a change order. A newly created draft may not be immediately available through the read resource.

### Field availability and mandatory fields

Fields are dynamically discovered from Oracle REST metadata. Only searchable fields can be used in matching rules; only supported writable fields can be modified. System-generated identifiers are read-only. Purchase Order write fields are limited to compatible fields shared by the read and draft resources. Required draft-only fields may limit creation through the standard integration. Oracle performs final validation. The current metadata design may display creation-required fields in Update; verify partial updates in your environment.

### Search operators and dates

Equal to is the currently demonstrated operator. Less than, Greater than, Less than or equal to and Greater than or equal to require field-type validation and Docusign app-specific enablement. Do not assume these are available until enabled and tested. Use `YYYY-MM-DD` for date-only fields and ISO 8601 with timezone for DateTime searches. Current DateTime equality handling searches a 24-hour range starting at the supplied timestamp, rather than exact timestamp equality. Timestamp ordering requires further validation. Certain characters, including semicolons and control characters, are restricted in search values.

### Record limits and identifiers

The displayed Maestro Read configuration returns at most five records for Multiple records and the first match for A single record. Use `POHeaderId` and `SupplierId` for record-specific operations, not the business reference numbers. Preserve identifiers as returned by the integration.

### Child resources

Standard integration scope is supported header-level fields and attachments. Purchase Order lines, schedules and distributions, and Supplier sites, addresses, contacts and bank accounts are outside the current standard scope. A header-level SupplierSite field does not imply support for the supplier sites child resource.

### Attachments

The integration currently limits uploads to 20 MB per file; Oracle and Docusign restrictions may impose additional limits. Purchase Order uploads use the configured attachment category (currently `TO_SUPPLIER`); verify that this category is appropriate for the intended document visibility. Supplier attachments depend on Oracle configuration. Existing Oracle attachments cannot be downloaded through this extension.

### Authentication and permissions

Oracle authentication currently uses username and password; the Docusign connection uses OAuth authorization. Oracle credentials are stored encrypted by the integration service. Use an authorized account with appropriate procurement roles and data access. The current connection validation uses Purchase Order access, so a supplier-only account may not pass connection validation. Oracle E-Business Suite is outside the current scope.
## Important Information and Limitations

1. The extension currently supports Purchase Orders and Suppliers in Oracle Fusion Cloud.
2. The availability of fields for searching, creating and updating records depends on Oracle Fusion field definitions and user permissions.
3. The **Equal to** comparison operator is currently available in Docusign Workflow Builder. Additional comparison operators are subject to Docusign enablement.
4. When manually entering a date in Workflow Builder, use the date format displayed in the date selection field (`MM/DD/YYYY` in the illustrated configuration).
5. A single-record search returns the first matching record, while multiple-record searches return up to five matching records.
6. Certain special characters, such as semicolons, are restricted in search values. Wildcard searches such as Contains, Starts with and Ends with are currently not supported.
7. Purchase Order creation, updates and document uploads are subject to Oracle Fusion's Purchase Order status and lifecycle restrictions.
8. Purchase Order lines, schedules, distributions, Supplier sites, addresses and contacts are currently not supported as separate child-resource operations.
9. When updating records or uploading documents, select the appropriate record identifier based on the selected business object:
   - **Purchase Orders:** POHeaderId
   - **Suppliers:** SupplierId
10. The maximum supported attachment size is 20 MB per file, subject to Oracle Fusion and Docusign restrictions.
11. The extension supports uploading documents to Oracle Fusion. Downloading, deleting or replacing existing attachments is currently not supported.
12. All operations are subject to Oracle Fusion user permissions, mandatory field requirements and business validation rules.

## Frequently Asked Questions

### Do I need separate connections for Purchase Orders and Suppliers?

No. Both objects can use the same connection if the account has appropriate permissions.

### Why is Draft Purchase Orders not a separate object?

The integration exposes a single Purchase Orders object and selects the appropriate REST resource internally.

### Can I update an approved Purchase Order?

Not necessarily. Oracle lifecycle rules apply and a change order may be required.

### Can I create records?

Create is displayed in Workflow Builder. Actual creation depends on mandatory fields, API permissions and successful environment-specific validation.

### Can I retrieve Supplier Sites or Purchase Order Lines?

Child-resource retrieval and modification are outside the standard scope.

### Can I store signed documents against a Supplier?

Yes, using SupplierId and the suppliers destination, subject to permissions and attachment configuration.

### Can I download existing Oracle documents?

No. The current extension supports upload only.

### What if my password changes?

Reconnect using updated Oracle credentials if the connection no longer authenticates.

### How do I revoke access?

Remove or disconnect the connection using Docusign connection management. Contact your administrator to revoke associated Oracle or integration-service access if needed.

## Need Help or Custom Support?

Contact **ePillars Systems LLC** for onboarding, authentication, workflow configuration or additional integration requirements.

- **Email Support:** [support@epillars.com](mailto:support@epillars.com)
- **Contact Portal:** [https://www.epillars.com/contact](https://www.epillars.com/contact)
- **Website:** [https://www.epillars.com](https://www.epillars.com)

Oracle reference: [Oracle Fusion Cloud Procurement documentation](https://docs.oracle.com/en/cloud/saas/procurement/).
