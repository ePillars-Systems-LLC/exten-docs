# Oracle Fusion for Docusign IAM

Learn how to configure and use the **Oracle Fusion Extension for Docusign** to connect your Oracle Fusion Cloud environment with Docusign, retrieve business information, create and update supported records, and store completed signed documents.

## Overview

The Oracle Fusion Extension for Docusign, developed by **ePillars Systems LLC**, integrates Oracle Fusion Cloud Procurement with Docusign eSignature and Maestro workflows.

The integration enables users to:

- Connect Oracle Fusion Cloud environments to Docusign.
- Retrieve Purchase Order and Supplier information.
- Search and select existing Oracle Fusion records.
- Create and update supported business records through Docusign workflows.
- Store completed signed documents as attachments against Oracle Fusion records.
- Configure Private or Shared connections according to business requirements.
- Dynamically retrieve available business fields based on Oracle Fusion metadata.

### Supported Business Objects

| Business Object | Description |
|---|---|
| Purchase Orders | Retrieve purchase order information, create and update eligible draft purchase orders, and store document attachments. |
| Suppliers | Retrieve supplier information, create and update supported supplier records, and store document attachments. |

The availability of individual operations depends on Oracle Fusion configuration, record status, user permissions and supported API capabilities.

## How to Install and Configure

### Step 1: Locate the Oracle Fusion App in Docusign App Center

In your Docusign account, navigate to **App Center** and search for the Oracle Fusion extension by **ePillars Systems LLC**.

Follow the available installation or partner-assisted onboarding instructions.

### Step 2: Connect Your Oracle Fusion Account

1. Open the Oracle Fusion extension from Docusign App Center.
2. Click **Connect Account**.
3. Review the authorization information and click **Install and Authorize**, where applicable.

### Step 3: Choose the Connection Type

Select the connection type that meets your organization's requirements.

- **Private:** The connection is intended for the individual connection owner.
- **Shared:** The connection can be made available to authorized users according to Docusign connection-sharing settings.

Choose the appropriate connection type and click **Next**.

### Step 4: Name Your Oracle Fusion Connection

Enter a meaningful name to identify your Oracle Fusion connection.

For example:

- Oracle Fusion Production
- Oracle Fusion Test Environment
- Oracle Fusion Procurement

Click **Login** to continue.

### Step 5: Enter Your Oracle Fusion Connection Details

The Oracle Fusion connection page will appear.

Enter the following information:

- **Oracle Fusion Base URL:** Your Oracle Fusion Cloud environment URL, for example, `https://yourcompany.fa.oraclecloud.com`.
- **Username:** Your authorized Oracle Fusion user account.
- **Password:** The password associated with your Oracle Fusion account.

Enter only the base URL. Do not include REST API endpoint paths or query parameters.

Submit the connection details. The application validates the connection before proceeding to authorization.

### Step 6: Grant User Consent

Review the connection information and requested integration access.

Click **Allow Access** to authorize the connection.

After successful authorization, Docusign completes the connection process.

## How to Use the App

Open **Docusign Maestro Workflow Builder**, select the workflow you want to configure, and click **Add Step**.

Select the appropriate Oracle Fusion extension action.

## 1. Read Data from Oracle Fusion

Use **Read from Oracle Fusion** to retrieve business information and make it available to subsequent workflow steps.

### Step 1: Select the connection and business object

1. Add the Read from Oracle Fusion step.
2. Select your configured Oracle Fusion connection.
3. Select one of the available business objects:
   - Purchase Orders
   - Suppliers
4. Click **Next**.

### Step 2: Choose which fields to read

Click **Add or Remove Fields** and select the required business fields.

#### Purchase Order Fields

Examples of available fields include:

| Field | Description |
|---|---|
| POHeaderId | Unique Purchase Order identifier |
| OrderNumber | Purchase Order number |
| Status | Purchase Order status |
| Supplier | Supplier name |
| SupplierId | Supplier identifier |
| SupplierSite | Supplier site |
| Buyer | Buyer name |
| CreationDate | Purchase Order creation date |
| Ordered | Ordered amount |

#### Supplier Fields

Examples of available fields include:

| Field | Description |
|---|---|
| SupplierId | Unique Supplier identifier |
| Supplier | Supplier name |
| SupplierNumber | Supplier number |
| TaxRegistrationCountry | Tax registration country |
| TaxpayerCountry | Taxpayer country |

The available fields are dynamically retrieved from Oracle Fusion and may vary depending on the environment and supported metadata.

Click **Save and Exit**, then continue to the next section.

### Step 3: Configure the record matching rule

1. Under **Which records are you reading from?**, select the field to search.
2. Select an available comparison operator.
3. Enter a value or select the corresponding workflow variable.
4. Click **Done**.
5. Choose **A single record** or **Multiple records**, depending on the expected results.
6. Click **Apply**.

#### Example 1: Search for a Purchase Order

| Configuration | Value |
|---|---|
| Business Object | Purchase Orders |
| Search Field | OrderNumber |
| Operator | Equal to |
| Workflow Field | Purchase Order Number |

The workflow retrieves Purchase Order information matching the supplied Purchase Order number.

#### Example 2: Search for a Supplier

| Configuration | Value |
|---|---|
| Business Object | Suppliers |
| Search Field | SupplierNumber |
| Operator | Equal to |
| Workflow Field | Supplier Number |

The workflow retrieves Supplier information matching the supplied Supplier number.

For operations requiring a specific record, retain the POHeaderId or SupplierId returned by the Read step.

## 2. Create Records in Oracle Fusion

Use **Writeback to Oracle Fusion** with the **Create** setting to create supported records using workflow data.

### Step 1: Choose the destination and Create action

1. Add the Writeback to Oracle Fusion step.
2. Select the Oracle Fusion connection.
3. Select Purchase Orders or Suppliers.
4. Under **Write settings**, select **Create**, where available.
5. Click **Next**.

### Step 2: Map the business fields

1. Click **Add or Remove Fields**.
2. Select the fields required for record creation.
3. Enter fixed values or map values from earlier workflow steps.
4. Ensure all mandatory Oracle Fusion fields are populated.
5. Click **Apply**.

### Creating Purchase Orders

Purchase Order creation uses the Oracle Fusion Draft Purchase Orders REST resource.

The created Purchase Order remains subject to Oracle Fusion's procurement, validation, submission and approval processes.

Creating a draft Purchase Order does not automatically submit or approve it.

### Creating Suppliers

Supplier creation is subject to Oracle Fusion's supplier registration requirements, mandatory fields, duplicate validations and user permissions.

Creating a supplier record does not automatically create supplier sites, addresses, contacts or bank accounts.

## 3. Update Existing Oracle Fusion Records

Use **Writeback to Oracle Fusion** with the **Update** setting to modify supported fields on existing records.

### Step 1: Choose the destination and Update action

1. Add the Writeback to Oracle Fusion step.
2. Select your Oracle Fusion connection.
3. Select Purchase Orders or Suppliers.
4. Under **Write settings**, choose **Update**.
5. Click **Next**.

### Step 2: Select fields and map their new values

1. Click **Add or Remove Fields**.
2. Select the supported fields you want to update.
3. Enter fixed values or map workflow variables.
4. Click **Next**.

Only fields supported for update by the extension and Oracle Fusion can be modified.

### Step 3: Identify the record to update

Use the unique Oracle Fusion record identifier returned by an earlier workflow step.

#### Updating a Purchase Order

| Configuration | Value |
|---|---|
| Business Object | Purchase Orders |
| Matching Field | POHeaderId |
| Operator | Equal to |
| Workflow Field | POHeaderId from an earlier Read step |

Purchase Order updates are performed through the Draft Purchase Orders REST resource and are subject to the current Purchase Order status.

#### Updating a Supplier

| Configuration | Value |
|---|---|
| Business Object | Suppliers |
| Matching Field | SupplierId |
| Operator | Equal to |
| Workflow Field | SupplierId from an earlier Read step |

Click **Done**, then **Apply**.

**Important:** Always use the correct unique record identifier. Avoid broad matching conditions that could identify multiple records.

## 4. Store Signed Documents in Oracle Fusion

Use the extension's **File Output System of Record** action to store completed Docusign documents as attachments against existing Oracle Fusion records.

### Step 1: Choose the file to store

1. Add the Oracle Fusion File Output extension step.
2. Select a document or envelope made available by an earlier workflow step.
3. Click **Next**.

Ensure that the selected document is available and that the signing process has completed if you intend to store a signed document.

### Step 2: Select the Oracle Fusion destination

1. Select your Oracle Fusion connection.
2. Select the destination business object.
3. Map the corresponding unique record identifier.

| Business Object | Record Identifier |
|---|---|
| Purchase Orders | POHeaderId |
| Suppliers | SupplierId |

Click **Next**.

### Step 3: Configure the stored file name

1. Enter the desired file name or use workflow variables.
2. Review the selected business object and record identifier.
3. Click **Apply**.

Example file names:

- `PO_10001_Signed_Agreement.pdf`
- `Supplier_100073_Signed_Contract.pdf`

When the workflow runs successfully, the selected document is uploaded as an attachment against the specified Oracle Fusion record.

The attachment operation does not replace the original Purchase Order or Supplier record.

## Important Information and Limitations

### 1. Purchase Order Status and Lifecycle

Purchase Orders are presented as a single business object in Docusign.

Internally, the integration uses different Oracle Fusion REST resources depending on the operation.

| Operation | Oracle REST Resource |
|---|---|
| Read and Search | purchaseOrders |
| Create | draftPurchaseOrders |
| Update | draftPurchaseOrders |
| Store Documents | draftPurchaseOrders |

Purchase Order updates and document uploads are subject to the availability of the corresponding draft record and Oracle Fusion lifecycle restrictions.

Approved, closed, cancelled or otherwise restricted Purchase Orders may not support direct modification. Certain changes may require an Oracle Fusion change order or another procurement process.

### 2. Dynamic Field Availability

The extension dynamically retrieves field definitions from Oracle Fusion REST API metadata.

- Not all Oracle Fusion fields are searchable.
- Not all readable fields can be created or updated.
- System-generated identifiers are read-only.
- Mandatory fields must be populated during record creation.
- Field availability may vary between Oracle Fusion environments.
- Purchase Order write fields are limited to compatible fields exposed by the integration.

Oracle Fusion performs the final validation of all submitted values.

### 3. Search Operators

The availability of comparison operators in Docusign Workflow Builder is controlled by Docusign.

The standard search configuration uses **Equal to**.

Additional comparison operators, including Less than, Greater than, Less than or equal to, and Greater than or equal to, are subject to application support, field-type compatibility and Docusign enablement.

Only operators available in Workflow Builder should be used.

### 4. Date and DateTime Fields

When manually entering a date value, use the ISO date format:

`YYYY-MM-DD`

For example:

`2026-12-11`

DateTime values should include timezone information where required.

For DateTime equality searches, the integration may search within a 24-hour range starting from the supplied date and time.

Search results may depend on the timezone supplied by the workflow.

### 5. Unique Record Identifiers

The extension uses Oracle Fusion internal identifiers for record updates and document attachments.

- Purchase Orders: POHeaderId
- Suppliers: SupplierId

Purchase Order Number and Supplier Number are business reference numbers and should not be substituted for internal record identifiers when an internal identifier is required.

### 6. Child Resources

The current integration scope is limited to supported Purchase Order and Supplier header-level fields and document attachments.

The following child-resource operations are not included in the standard integration:

- Purchase Order lines
- Purchase Order schedules
- Purchase Order distributions
- Supplier sites
- Supplier addresses
- Supplier contacts
- Supplier bank accounts

Contact ePillars Systems LLC for additional integration requirements.

### 7. Document Attachments

The extension supports uploading documents to Oracle Fusion.

- The current integration file-size limit is 20 MB per file.
- Oracle Fusion attachment restrictions and permissions also apply.
- Purchase Order attachments use the configured Oracle attachment category.
- Supplier attachments are subject to the applicable Oracle Fusion attachment configuration.
- Existing Oracle Fusion documents cannot be downloaded through the current extension.
- Document uploads do not automatically submit or approve Oracle Fusion records.

### 8. Authentication and Security

The current integration supports Oracle Fusion username and password authentication.

The extension uses an OAuth authorization process to establish the connection with Docusign.

Oracle Fusion credentials are stored in encrypted form by the integration service.

Users must have the appropriate Oracle Fusion roles, privileges and data access permissions for the required business operations.

### 9. Special Characters in Search Values

Certain special characters and control characters are restricted in search values.

Search behavior also depends on Oracle Fusion REST API query capabilities and field definitions.

### 10. Environment Compatibility

The extension is designed for Oracle Fusion Cloud Procurement using the supported Oracle Fusion REST APIs.

Oracle E-Business Suite and other Oracle ERP products are outside the current integration scope.

## Frequently Asked Questions

### Do I need separate connections for Purchase Orders and Suppliers?

No. Both business objects can be accessed through the same Oracle Fusion connection, provided the connected user has the required permissions.

### Why are Draft Purchase Orders not displayed as a separate business object?

The extension simplifies the user experience by presenting Purchase Orders as a single business object.

The appropriate Oracle Fusion REST resource is selected internally based on the requested operation.

### Can I update an approved Purchase Order?

Not necessarily. Updates depend on the Purchase Order status and Oracle Fusion procurement rules. An approved Purchase Order may require a change order before modification.

### Can I create Purchase Orders and Suppliers?

The extension provides record creation capabilities for supported objects, subject to Oracle Fusion API requirements, mandatory fields and user permissions.

### Can I retrieve Supplier Sites and Purchase Order Lines?

Child-resource retrieval and modification are not included in the current standard integration.

### Can I store signed documents against a Supplier record?

Yes. The File Output action can upload a document against a Supplier record using its SupplierId.

### Can I download existing documents from Oracle Fusion?

No. The current extension supports document upload only.

### Can multiple users connect using different Oracle Fusion accounts?

The integration supports separate Oracle Fusion connections, subject to the configured connection permissions and authentication requirements.

### What is the difference between Private and Shared connections?

- **Private:** Intended for the individual connection owner.
- **Shared:** Can be made available to authorized users according to Docusign connection-sharing settings.

### What happens if my Oracle Fusion password changes?

The connection may need to be reconfigured using the updated Oracle Fusion credentials.

### Does creating or updating a record bypass Oracle Fusion approval processes?

No. Oracle Fusion business rules, validations, security permissions and approval requirements continue to apply.

### How do I revoke access?

Disconnect or remove the connection using the available Docusign connection-management options. Contact your administrator if the associated Oracle Fusion integration access must also be revoked.

## Need Help or Custom Support?

If you encounter issues configuring authentication, retrieving Oracle Fusion records, creating workflows, updating records or storing signed documents, contact **ePillars Systems LLC**.

- **Email Support:** [support@epillars.com](mailto:support@epillars.com)
- **Contact Portal:** [https://www.epillars.com/contact](https://www.epillars.com/contact)
- **Website:** [https://www.epillars.com](https://www.epillars.com)
