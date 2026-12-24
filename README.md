<picture>
  <source media="(max-width: 640px)" srcset="docs/assets/banner-phone.svg">
  <img src="docs/assets/banner.svg" width="100%" alt="GigKavach: income cover that pays delivery workers when weather and disruption cut their day short">
</picture>

<p align="center">
<br>
<b>Team hackathon project</b> (this is a fork, team Quadcore) &nbsp;·&nbsp; <b>My part:</b> the fraud models and ML, plus frontend, integration and the WhatsApp bot &nbsp;·&nbsp; <a href="#watch-it">Walkthrough</a> &nbsp;·&nbsp; <a href="docs/GUIDE.md">Technical guide</a>
</p>

## The idea

A delivery partner who cannot work through a storm or a smog day loses that day's pay, and an insurance claim is too slow and too heavy for it. GigKavach pays automatically instead. It watches local conditions, and when a pin code crosses a disruption threshold it checks who is eligible, screens for fraud and works out a payout. The worker never files a claim.

<table>
  <tr>
    <td width="33%" valign="top"><h3>A disruption index</h3>Weather, air quality, news and platform signals are combined into one score for each pin code, refreshed every 5 minutes.</td>
    <td width="33%" valign="top"><h3>Fraud screening</h3>Claims are scored on GPS, device and timing behaviour, so spoofed locations and shared devices stand out.</td>
    <td width="33%" valign="top"><h3>Payouts by model</h3>An XGBoost model sets the payout amount. Transfers run in test mode only.</td>
  </tr>
</table>

## How it works

<picture>
  <source media="(max-width: 640px)" srcset="docs/assets/flow-phone.svg">
  <img src="docs/assets/flow.svg" width="100%" alt="Signals feed a per pin code disruption index, then eligibility and fraud checks, then a payout, then the worker is told on WhatsApp">
</picture>

The index has five layers so it keeps working when a feed fails: live weather and air-quality APIs, backup sources, news and alert-feed language extraction, platform congestion data, and a cache of the last good value.

## My part: catching fraud

I owned the fraud and ML side. Claims go through two stages: an Isolation Forest trained only on legitimate worker behaviour flags what looks unusual, then an XGBoost classifier decides on the flagged claims. The features describe GPS against IP location, claims bunched in one zone within minutes, device sharing across workers, movement patterns and earnings history. The model write-up is in [`reports/FRAUD_DETECTION_MODEL_DOCUMENTATION.md`](reports/FRAUD_DETECTION_MODEL_DOCUMENTATION.md).

I also worked on the React dashboard, backend integration and the WhatsApp onboarding bot.

## Watch it

https://github.com/user-attachments/assets/c0a9ec06-e782-43ed-9b68-72298f5b8bcb

<sub>About 55 seconds: the problem, the approach, how it fits together, then a real run of 76 unit tests (the four test files that need no Supabase). Payouts run in test mode. The team's full product walkthrough is [here](https://1drv.ms/v/c/7bd7439be05079b7/IQDJxlimakBJQKvXDtoXzXlvAb_rSXevm4Kt59nV4PIHC6E?e=PCydFh).</sub>

## Run it

The three parts are a FastAPI backend, a React dashboard and a Node.js WhatsApp bot. Create an untracked `.env.secrets` file in the repository root with the Supabase, Tomorrow.io, OpenAQ and AQICN keys, then:

```bash
chmod +x startup_suite.sh
./startup_suite.sh          # starts all three and prints the WhatsApp QR code
```

Or one at a time:

```bash
cd backend && python -m venv venv && source venv/bin/activate
pip install -r requirements.txt && uvicorn main:app --port 8000
cd frontend && npm install && npm run dev -- --port 3000
cd whatsapp-bot && npm install && node bot.js
```

API reference: [`docs/API_REFERENCE.md`](docs/API_REFERENCE.md). Setup details and troubleshooting: [technical guide](docs/GUIDE.md).

<details>
<summary><b>Main API endpoints</b></summary>

<br>

| Method | Endpoint | What it does |
|---|---|---|
| `GET` | `/api/v1/dci/{pincode}` | Current disruption index for a pin code |
| `POST` | `/api/v1/workers/register` | Onboard a worker, used by the WhatsApp bot |
| `POST` | `/api/v1/payouts/calculate` | Payout amount from the model |
| `POST` | `/api/v1/fraud/check` | Fraud score for a claim |
| `POST` | `/api/v1/demo/trigger` | Trigger a demo disruption from the judge console |

</details>

<details>
<summary><b>Stack and team</b></summary>

<br>

React 19 with Vite, TypeScript and Tailwind, Leaflet and Recharts. FastAPI, PostgreSQL and APScheduler. XGBoost, scikit-learn and Hugging Face models. Twilio for WhatsApp, Razorpay in test mode for UPI payouts, Tomorrow.io, AQICN and OpenStreetMap for data.

| Member | Role |
|---|---|
| V Saatwik | ML models and fraud detection |
| Sumukh Shandilya | Backend and the disruption index engine |
| Vijeth | Frontend and dashboard design |
| Varshit | WhatsApp and API integration |

</details>

<sub>Built for a hackathon. The hosted demo from the event is no longer maintained.</sub>
