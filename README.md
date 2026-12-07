# Stock monitor and order automation

A Node.js tool that watches a product's stock status on a B2B wholesaler ordering portal and places an order as soon as it is back in stock. It was built for a customer who needed to reorder a specific health-care product that was often out of stock. It runs on Heroku during Swedish working hours and is controlled from a small web dashboard.

## How it works

1. A headless browser (Puppeteer) logs in to the portal with the account credentials from the environment.
2. During working hours it opens the product page at randomised intervals and reads the stock status text.
3. When the product is available, it adds the configured quantity to the cart and goes through checkout.
4. An Express server provides a dashboard with live status over WebSockets, plus endpoints to start and stop the automation.
5. `node-schedule` starts the automation at 07:00 and stops it at 18:00 on weekdays, skipping a hard-coded list of Swedish public holidays (2024 dates only).

## Tech stack

Node.js 18+, Puppeteer (Playwright for some of the test scripts), Express, ws, node-schedule, winston. Deployed on Heroku.

## Running locally

```bash
npm install
cp .env.example .env     # then fill in the values
npm start                # dashboard on http://localhost:3000
```

Main environment variables (names only): `MEPIFORM_USERNAME`, `MEPIFORM_PASSWORD`, `PORT`, `HEADLESS_MODE`, `HEROKU_MODE`, `GOOGLE_CHROME_BIN`. `.env.example` lists further options from the generic monitor in `src/` (login URL and CSS selectors, order limits, active hours, SMTP).

Server endpoints: `GET /health`, `GET /start-automation`, `GET /stop-automation`, `GET /automation-status`.

## Deployment

```bash
./deploy-mepiform-heroku.sh
```

The `Procfile` defines a `web` process (dashboard and scheduler) and a separate `scheduler` process. See `HEROKU-DEPLOYMENT.md` for details.

## Project layout

- `mepiform-heroku-server.js`: entry point (Express server, work-hours scheduling)
- `mepiform-order-system.js`: login, stock check and ordering
- `mepiform-monitor-dashboard.js`: dashboard and WebSocket updates
- `src/`: an earlier, generic version of the monitor with configurable selectors
- The many `test-*.js` and `*-login*.js` files at the root are one-off scripts from finding the portal's login flow and selectors.

## Use

Automated ordering should only be used with the portal operator's permission and within its terms of service.

## License

This project is licensed under the MIT License.
