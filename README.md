# Mini ERP + CRM Operations Portal

A full-stack operations portal for a wholesale/distribution business. It satisfies the case-study flow: role-aware sign-in, customer CRM, product inventory, immutable stock movements, and draft-to-confirmed sales challans.

## Architecture

`React + Vite` → `Express REST API (TypeScript)` → `PostgreSQL`

The API uses JWT bearer tokens. Roles are `ADMIN`, `SALES`, `WAREHOUSE`, and `ACCOUNTS`. Route middleware restricts write operations (sales/customer actions vs. warehouse/inventory actions).

## Critical business rules

- A challan is initially `DRAFT`; it cannot affect stock.
- Confirming a challan locks its products inside one PostgreSQL transaction, validates every requested quantity, writes `OUT` stock movements, then marks it `CONFIRMED`.
- Stock never goes below zero. Insufficient stock returns HTTP `422`.
- Challan line items save name, SKU, and price snapshots, preserving historical documents if the product later changes.
- Product creation records the initial stock as an `IN` movement.

## Run locally

Prerequisites: Node.js 20+ and PostgreSQL 14+.

1. Create the database: `createdb mini_erp`
2. Run `psql -d mini_erp -f backend/sql/schema.sql`
3. Copy `backend/.env.example` to `backend/.env` and set `DATABASE_URL` and a secure `JWT_SECRET`.
4. In `backend`: run `npm install`, then `npm run seed`, then `npm run dev`.
5. In another terminal, in `frontend`: run `npm install`, then `npm run dev`.
6. Open the URL Vite displays (normally `http://localhost:5173`). Optional: set `VITE_API_URL` when the API is hosted elsewhere.

## Demo credentials

All seeded accounts use `password123`.

| Role | Email |
| --- | --- |
| Admin | admin@example.com |
| Sales | sales@example.com |
| Warehouse | warehouse@example.com |
| Accounts | accounts@example.com |

## API guide

| Method | Route | Purpose |
| --- | --- | --- |
| POST | `/auth/login` | Get JWT |
| GET/POST | `/customers` | Search/paginate or create customer |
| GET/PUT | `/customers/:id` | Details/follow-ups or edit |
| POST | `/customers/:id/followups` | Add CRM note |
| GET/POST | `/products` | List or create products |
| GET/POST | `/products/:id/movements` | Audit / add stock movement |
| GET/POST | `/challans` | List / create draft challans |
| GET | `/challans/:id` | Challan and snapshots |
| POST | `/challans/:id/confirm` | Confirm and deduct stock |

Import `postman_collection.json` into Postman. Set its `baseUrl` and paste a login token into `token`.

## Validation & statuses

Requests are validated with Zod, meaningful HTTP errors are returned (`400`, `401`, `403`, `404`, `409`, `422`), and customer listing supports `?search=&page=&limit=`. The responsive UI provides dashboard metrics, customers search/add flow, products with low-stock flag, and challan/inventory visibility.

## Deployment

Deploy `frontend` to Vercel/Netlify with `VITE_API_URL=https://your-api`. Deploy `backend` to Render/Railway with `DATABASE_URL`, `JWT_SECRET`, and `PORT`; run `schema.sql` then `npm run seed` against a managed PostgreSQL database.

## Known limitations

The UI deliberately concentrates on the most demonstrable workflow; editing customers, stock adjustment and challan creation/confirmation remain fully available via documented REST endpoints but could be expanded into additional UI forms. There is no PDF export, S3 upload, Docker image, CI workflow, or cancellation stock-reversal workflow.
