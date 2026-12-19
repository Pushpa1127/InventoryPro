# InventoryPro

A multi-organization inventory and warehouse management system built using the MERN stack. It helps organizations manage products, sellers, suppliers, purchase orders, goods receiving, inspection, putaway and stock tracking.

The application uses role-based permissions, organization-specific configurations and audit logs to manage and track important operations.

**Client:** React 19, Vite, Tailwind CSS 4, Redux Toolkit, React Router 7

**Server:** Node.js, Express 5, Mongoose 9, MongoDB, JWT Authentication

---

## Contents

- [Live Demo](#live-demo)
- [Key Ideas](#key-ideas)
- [Users, Roles and Permissions](#users-roles-and-permissions)
- [The Full Flow](#the-full-flow)
- [Stock Tracking](#stock-tracking)
- [Dashboard](#dashboard)
- [Logs](#logs-audit-trail)
- [Configuration](#configuration)
- [Screenshots](#screenshots)
- [Menu Structure](#menu-structure)
- [Project Structure](#project-structure)
- [Getting Started](#getting-started)
- [API Overview](#api-overview)
- [Code0 AI Development Activities](#code0-ai-development-activities)
- [Conventions](#conventions)
- [Known Limitations](#known-limitations)
- [AI Development Experience](#ai-development-experience)

---

## Live Demo

The application currently runs locally. A public demo is not available yet.

- **Frontend:** http://localhost:3000
- **Backend API:** http://localhost:5000
- **Database:** MongoDB local database (`inventorypro`)

---

## Key Ideas

- **Multi-organization:** Each organization has its own users, roles, products, suppliers, sellers, inventory and settings.
- **Permission-based:** Access is controlled through roles and permissions.
- **Configuration-driven:** Organizations can enable or disable modules such as Purchase Orders, Gate Entry and GRN.
- **Auditable:** Important operations are recorded in audit logs.
- **Stock tracking:** Stock changes are recorded through inventory transactions.

---

## Users, Roles and Permissions

| User Type | Description |
|---|---|
| System Admin | Platform-level administrator who creates and manages organizations. |
| Network Admin | Administrator who manages users, roles and operations within an organization. |
| Support User | Protected support account created automatically for an organization. |
| Custom Roles | Roles created with specific permissions and assigned to users. |

Permissions control which operations users can perform.

Examples include:

- View, create and edit categories.
- View, create and edit products.
- Manage sellers and suppliers.
- Manage purchase orders and receiving.
- Manage inventory and stock.
- View audit logs.
- Manage users, roles and configuration.

---

## The Full Flow

The application follows this inventory workflow:

```text
Seller → Supplier → Product

Purchase Order
      ↓
Gate Entry
      ↓
GRN (Goods Receipt Note)
      ↓
Inspection
      ↓
Putaway
      ↓
Inventory (Stock)
```

### 1. Catalog

- Categories group similar products.
- Sellers represent companies from which goods are purchased.
- Suppliers belong to sellers and provide goods.
- Products contain details such as name, SKU, barcode, category, seller, unit and price.

### 2. Purchase Order

A purchase order records the products and quantities ordered from a seller and supplier.

It includes:

- Seller and supplier details.
- Order date.
- Products and quantities.
- Price per unit.
- Total order amount.
- Purchase order status.

### 3. Gate Entry

Gate Entry records the arrival of goods at the organization.

It includes:

- Purchase order or delivery source.
- Arrival date and time.
- Vehicle number.
- Driver details.
- Number of packages.
- Invoice or challan number.

### 4. GRN (Goods Receipt Note)

GRN records the actual quantity received and inspected.

- Records received quantities.
- Supports barcode scanning.
- Separates passed and failed quantities.
- Updates the related purchase order and gate entry.

Only passed quantities are available for putaway.

### 5. Putaway

Putaway records the process of storing inspected goods into inventory.

- Adds passed quantities to stock.
- Supports partial putaway.
- Maintains putaway records.

### 6. Inventory – Stock Overview

Stock Overview displays the available product quantities.

- Stock is added through putaway.
- Users with the required permission can increase or decrease stock.
- Manual stock adjustments require a reason.
- Stock transactions maintain the history of changes.

---

## Stock Tracking

Stock Tracking follows deliveries through the inventory workflow.

It displays the current stage of each delivery, such as:

- Awaiting delivery.
- At the gate.
- Awaiting inspection.
- Awaiting putaway.
- Completed.
- Cancelled.

Users can view the delivery progress and identify the next required action.

---

## Dashboard

The dashboard provides an overview of inventory and warehouse activities.

It includes:

- Open purchase orders.
- Deliveries waiting at the gate.
- Items awaiting inspection.
- Products in stock.
- Out-of-stock products.
- Recent activities.
- Inventory charts and summary information.

Dashboard information depends on the user's permissions and organization configuration.

---

## Logs (Audit Trail)

The application maintains audit logs for important operations.

| Log Page | Records |
|---|---|
| Inventory Logs | Purchase orders, gate entries, GRNs, putaways and stock changes |
| Configuration Logs | Configuration and setting changes |
| Catalog Logs | Categories, products, sellers and suppliers |
| User & Role Logs | User and role activities |

Logs help track who performed an operation and when it happened.

---

## Configuration

Organizations can manage their settings through Settings → Configuration.

Configuration includes:

- Enabling or disabling Purchase Order, Gate Entry and GRN modules.
- Managing over-receiving settings.
- Selecting available currencies.
- Selecting units of measurement.
- Adding organization-specific currencies and units.

---

## Screenshots

### Organization Dashboard

![Organization Dashboard](screenshots/organization-dashboard.png)

### Products

![Products](screenshots/products.png)

### Purchase Orders

![Purchase Orders](screenshots/purchase-orders.png)

### Stock Overview

![Stock Overview](screenshots/stock-overview.png)

### Inventory Logs

![Inventory Logs](screenshots/inventory-logs.png)

---

## Menu Structure

```text
Dashboard

Catalog
 ├── Categories
 └── Products

Inventory
 └── Stock Overview

Operations
 ├── Purchase Orders
 ├── Gate Entry
 ├── GRN
 ├── Putaway
 └── Stock Tracking

Seller
 ├── Sellers
 └── Suppliers

Logs
 ├── Inventory Logs
 ├── Configuration Logs
 ├── Catalog Logs
 └── User & Role Logs

Settings
 ├── Configuration
 ├── Roles
 └── Users
```

---

## Project Structure

```text
InventoryPro/
│
├── frontend/
│   ├── src/
│   │   ├── components/
│   │   ├── config/
│   │   ├── pages/
│   │   ├── routes/
│   │   ├── services/
│   │   ├── store/
│   │   └── utils/
│   ├── public/
│   └── package.json
│
├── backend/
│   ├── config/
│   ├── controllers/
│   ├── middleware/
│   ├── models/
│   ├── routes/
│   ├── services/
│   ├── utils/
│   ├── uploads/
│   ├── app.js
│   ├── server.js
│   └── package.json
│
├── screenshots/
├── .gitignore
└── README.md
```

### Frontend

- `pages/` – React pages for application features.
- `components/` – Reusable UI components.
- `services/` – API calls to the backend.
- `store/` – Redux state management.
- `routes/` – Application routing.
- `config/` – Application configuration.

### Backend

- `routes/` – Defines API endpoints.
- `controllers/` – Handles API requests and responses.
- `models/` – Defines MongoDB schemas using Mongoose.
- `middleware/` – Authentication, permissions and request handling.
- `services/` – Business logic.
- `config/` – Backend configuration.
- `utils/` – Helper functions and migrations.

---

## Getting Started

### Requirements

- Node.js and npm.
- MongoDB Community Server.
- Visual Studio Code or another code editor.

### 1. Clone the Repository

```bash
git clone <your-github-repository-url>
cd InventoryPro
```

### 2. Start the Backend Server

Open a terminal:

```bash
cd backend
npm install
```

Create a `.env` file inside the `backend` folder.

Example configuration:

```env
PORT=5000
MONGODB_URI=mongodb://127.0.0.1:27017/inventorypro
JWT_SECRET=your-secret-key

SUPER_ADMIN_NAME=InventoryPro Admin
SUPER_ADMIN_EMAIL=admin@example.com
SUPER_ADMIN_PASSWORD=change-this-password

SUPPORT_USER_NAME=InventoryPro Support
SUPPORT_USER_EMAIL=support@example.com
SUPPORT_USER_PASSWORD=change-this-password

CLIENT_URL=
```

Replace the example credentials and secret with your own private values.

Start the backend:

```bash
npm run dev
```

The backend runs at:

http://localhost:5000

### 3. Start the Frontend

Open another terminal:

```bash
cd frontend
npm install
```

Create a `.env` file inside the `frontend` folder:

```env
VITE_API_URL=http://localhost:5000
```

Start the frontend:

```bash
npm run dev
```

The frontend runs at:

http://localhost:3000

### 4. First Use

1. Log in using the System Admin credentials configured in the server environment.
2. Create an organization.
3. Log in as the organization's Network Admin.
4. Configure modules, currencies and units.
5. Create categories, sellers and suppliers.
6. Add products.
7. Create a purchase order.
8. Complete Gate Entry, GRN inspection and Putaway.
9. Check Stock Overview, Stock Tracking and Logs.

---

## API Overview

Backend API endpoints are organized under `/api`.

| Area | Base Path |
|---|---|
| Authentication | `/api/auth` |
| System | `/api/system` |
| Organizations | `/api/organizations` |
| Users | `/api/users` |
| Roles | `/api/roles` |
| Categories | `/api/categories` |
| Sellers | `/api/sellers` |
| Suppliers | `/api/suppliers` |
| Products | `/api/products` |
| Purchase Orders | `/api/purchase-orders` |
| Gate Entries | `/api/gate-entries` |
| GRNs | `/api/grns` |
| Putaways | `/api/putaways` |
| Inventory | `/api/inventory` |
| Stock Tracking | `/api/tracking` |
| Dashboard | `/api/dashboard` |
| Audit Logs | `/api/audit-logs` |
| Configuration | `/api/configuration` |

The frontend communicates with the backend through HTTP API requests using Axios.

The backend uses Express routes, controllers and Mongoose models to process requests and interact with MongoDB.

Protected API endpoints use JWT authentication and permission checks.

---

## Code0 AI Development Activities

### 1. Product Creation Workflow Analysis

- Used Code0 to trace the complete product creation workflow.
- Identified the React form, frontend API service, Express route, controller, Mongoose model and MongoDB collection.
- Independently verified the important frontend and backend files.
- **Outcome:** Understood how product data flows from the React frontend into MongoDB.

### 2. Authentication and Login Workflow

- Used Code0 to trace the login process from the React frontend to the backend.
- Identified the login API, authentication controller, password verification and JWT generation.
- Examined how the frontend stores and uses the authentication token.
- **Outcome:** Understood how users authenticate and access protected application features.

### 3. Role-Based Access Control Analysis

- Used Code0 to examine how roles and permissions are implemented.
- Identified permission configuration, authentication middleware and permission-checking middleware.
- Traced how backend APIs restrict access based on user permissions.
- **Outcome:** Understood how the application controls access for different user roles.

### 4. MongoDB Data Model Analysis

- Used Code0 to identify the Mongoose models and their relationships.
- Examined how products, categories, sellers, suppliers and inventory records are connected.
- Explored how organization information is used to separate data.
- **Outcome:** Understood the database structure and how related records are managed.

### 5. Error Handling Analysis

- Used Code0 to examine how the backend handles API errors.
- Identified handling for validation errors, duplicate records, invalid or expired JWT tokens, file upload errors, and missing resources.
- Reviewed the error middleware and response utility.
- **Outcome:** Understood how backend errors are converted into HTTP responses and how different error types are handled.

---

## Conventions

- Lists support pagination.
- Reusable UI components are maintained in the frontend.
- Backend routes and controllers are organized by feature.
- Mongoose schemas define the database structure.
- Authentication and permissions protect application operations.
- Stock changes are recorded as inventory transactions.
- Audit logs maintain a history of important operations.

---

## Known Limitations

- Audit logs do not contain historical activities from before audit logging was implemented.
- System Admin activities are not recorded in organization audit logs.
- Dashboard charts use UTC days.
- Stock Tracking follows the most recent 1000 documents per list.
- Uploaded images are stored locally and require persistent storage configuration for production deployment.

---

## AI Development Experience

Code0 was used to analyze five areas of the InventoryPro project:

- Product creation workflow.
- Authentication and login workflow.
- Role-based access control.
- MongoDB data models and relationships.
- Backend error handling.

Code0 helped identify important files and trace how different components work together. The findings were reviewed against the project files to improve understanding of the application architecture and workflows.