# Purchase Order Management (SAP BTP CAP)

A training project built with the SAP Cloud Application Programming Model (CAP). It lists purchase orders with their items, business partners and products through OData V4, with a Fiori Elements UI.

## Features
- CDS data model with 6 entities, plus CDS views including a total-amount aggregation by product
- OData V4 services with draft support for purchase orders
- Fiori Elements List Report and Object Page (`app/managepo`)
- Custom `boost` action (adds 5000 to an order's gross amount) and `toporder` function (10 largest orders by gross amount)
- Salary validation when creating or updating employees
- Role-based restrictions, including filtering employees by the viewer's bank
- Sample CSV data and translation files (German, Hindi, Telugu)

## Tech Stack
SAP CAP, Node.js, CDS, OData V4, Fiori Elements (SAPUI5), SQLite, SAP HANA Cloud, XSUAA, Approuter, MTA

## Data Model
```mermaid
erDiagram
    PURCHASEORDER ||--o{ POITEMS : contains
    PURCHASEORDER }o--|| BUSINESSPARTNER : "ordered with"
    POITEMS }o--|| PRODUCT : references
    PRODUCT }o--|| BUSINESSPARTNER : "supplied by"
    BUSINESSPARTNER }o--|| ADDRESS : "located at"
    EMPLOYEE
```

## Project Structure
| Path | Purpose |
|------|---------|
| `app/` | Fiori Elements UI, annotations and approuter |
| `db/` | CDS data model, views and CSV data |
| `srv/` | Service definitions and handlers |
| `mta.yaml` | MTA deployment descriptor |
| `xs-security.json` | XSUAA scopes and role templates |

## Run Locally
Requires Node.js.
```bash
git clone https://github.com/Govardhanraju02/SAP-BTP-CAPM.git
cd SAP-BTP-CAPM
npm install
npx cds watch
```
Open http://localhost:4004. The OData service is at `/odata/v4/CatalogService`. Local runs use mocked users, defined in `package.json`.

## Deploy to SAP BTP (Cloud Foundry)
Requires a subaccount with Cloud Foundry, SAP HANA Cloud and XSUAA, plus the MBT build tool and the CF MultiApps plugin.
```bash
mbt build
cf login
cf deploy mta_archives/mycapapp_1.0.0.mtar
```

## Roles
| Role | Purchase orders | Employees |
|------|-----------------|-----------|
| Viewer | Read | Read, filtered by bank |
| Editor | Write and delete | Write |

