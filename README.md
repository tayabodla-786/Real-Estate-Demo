# EstateFlow

EstateFlow is a frontend-only interactive demonstration for property, asset and consultancy management. The fictional workspace brings client relationships, property records, asset registers, inspections, maintenance, consulting projects, financial activity, documents and reporting together in one responsive interface.

## Demo scope

All records and values are fictional. Forms, status changes, notifications, reports, CSV exports and activity entries run in the browser. Changes persist in `localStorage` on the current device. No backend, database, authentication service, cloud document storage, email/SMS service, accounting integration or payment gateway is connected.

Property portfolio photographs are illustrative remote Unsplash images. The rest of the demo works without API keys or environment variables.

## Local development

```sh
npm install
npm run dev
```

Create and preview the production bundle:

```sh
npm run build
npm run preview
```

## Deploy to Vercel

Import this repository into Vercel and use the standard Vite settings:

- Build command: `npm run build`
- Output directory: `dist`
- Install command: `npm install`

`vercel.json` rewrites app routes to `index.html` for client-side navigation. There are no backend requirements or secrets.

## Reset demo records

Open **Settings → Reset demo workspace**. A confirmation restores the fictional sample records in this browser.
