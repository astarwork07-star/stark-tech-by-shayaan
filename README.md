# STARK TECH BY SHAYAAN

A single-shop phone repair and retail management platform built by customising [OpenRepairPOS](https://github.com/turkert/openrepairpos).

## Included modules

- Repair tickets, device check-in, diagnosis, job status and technician assignment
- Customer records and repair history
- Point of sale, invoices, deposits, partial payments and payment recording
- Spare-parts and retail inventory, serial/IMEI tracking and stock adjustments
- Used phone buy/sell register with IMEI 1/2, seller details, condition, purchase and additional costs, buyer/sale records and realised profit
- Repair price lists, appointments, purchase orders and reporting
- Staff roles, technician timers and commissions
- Customer repair-tracking links, REST API, webhooks and MCP integration

## STARK TECH defaults

- Brand: STARK TECH BY SHAYAAN
- Currency: INR (₹)
- Time zone: Asia/Kolkata
- Ticket prefix: STARK-REP-
- Invoice prefix: STARK-INV-
- Purchase-order prefix: STARK-PO-
- GST/tax rate: starts at 0 and must be configured for the shop's applicable tax treatment

These are application defaults. Confirm shop details, tax configuration, invoice requirements and payment workflows before production use.

## Run locally

Requirements: Node.js 22.5 or newer.

```bash
npm install
npm start
```

Open http://localhost:3000. For a fresh local database, complete the first-owner setup screen. Do not use sample or default credentials in production.

## Deploy to Cloudflare

This project uses a Cloudflare Worker and a Durable Object with SQLite storage. The Wrangler configuration is in `wrangler.jsonc`.

1. Install Node.js 22.5+ and Git.
2. Run `npm install`.
3. Authenticate with Cloudflare using `npx wrangler login`.
4. Review `wrangler.jsonc` and ensure the Durable Object migration is present.
5. Deploy with `npm run deploy`.
6. Open the Worker URL and immediately complete owner setup.
7. Before public access, configure a strong `SETUP_CODE` secret in the Worker settings and test login, roles, tracking links and backups.

Cloudflare free-plan quotas and feature availability can change. Check current limits before relying on free hosting for business-critical workloads.

## Important production checklist

- Set a strong setup code before the first owner account is created.
- Use unique, strong passwords and restrict staff roles.
- Keep API/MCP keys private; revoke unused keys.
- Verify customer tracking links do not expose private notes or sensitive device details.
- Configure notifications only after validating recipient and consent workflows.
- Test invoice numbering, GST settings, UPI/payment recording and refunds.
- Establish and test a database backup and recovery procedure.
- Verify seller identity and device ownership before buying used phones; store only minimal seller identity data (for example, the last four digits), and restrict access to these records.
- Do not store customer device unlock passcodes unless there is a clear operational need and an approved secure handling process.
- Run the test suite and a manual end-to-end test before entering real customer records.

## Original project and licence

This project is a modified derivative of **OpenRepairPOS** by turkert:

https://github.com/turkert/openrepairpos

The upstream project is distributed under the MIT License. The original `LICENSE` file and copyright notice are retained in this repository as required by that licence. This repository's branding and modifications do not imply endorsement by the upstream author.

## Project status

This repository is the STARK TECH rebranding and localisation work branch. It must pass build, automated tests, security review and real workflow testing before being treated as production-ready.
