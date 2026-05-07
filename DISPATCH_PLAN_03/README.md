# Dispatch Plan Generator — Farmley

A browser-based tool that generates today's Dispatch Plan from 4 input Excel files.

## How to use
1. Open the app
2. Upload each source tab as a separate Excel file:
   - **Dump** — master sales order data
   - **LEAD TIME** — Origin × Shipping State → Days lookup
   - **Appointments** — PO-No → appointment dates
   - **Dispatch Plan_yesterday** — previous day's plan (for remarks)
3. Click **Generate Dispatch Plan**
4. Export to Excel

## Deploy on Vercel
1. Push this folder to a GitHub repo
2. Go to [vercel.com](https://vercel.com) → New Project → Import repo
3. Framework: **Other** (static site)
4. Root directory: leave as-is
5. Click Deploy
