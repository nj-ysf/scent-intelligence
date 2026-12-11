<div align="center">

<img src="frontend/public/images/hero/abir-winter-hero.png" alt="ABIR N°1 on a snowy mountain top" width="100%" />

# Scent Intelligence

### A luxury perfume storefront that predicts purchase intent in real time and acts on it

**Next.js storefront · Django REST API · PostgreSQL · from-scratch CART decision tree · live coupon experiment**

![Next.js](https://img.shields.io/badge/Next.js-16-000000?style=for-the-badge&logo=nextdotjs&logoColor=white)
![React](https://img.shields.io/badge/React-19-61DAFB?style=for-the-badge&logo=react&logoColor=black)
![Django](https://img.shields.io/badge/Django-5.2-092E20?style=for-the-badge&logo=django&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-16-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)
![Python](https://img.shields.io/badge/Python-3.12-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-Compose-2496ED?style=for-the-badge&logo=docker&logoColor=white)

[Overview](#overview) ·
[Screenshots](#screenshots) ·
[How it works](#how-it-works) ·
[Quick start](#quick-start) ·
[Coupon offers](#coupon-offers) ·
[The model](#the-model) ·
[API](#api-reference) ·
[Roadmap](#roadmap)

</div>

---

## Overview

**Scent Intelligence** is the e-commerce site of **ABIR**, a fictional haute-parfumerie house. Behind the storefront, every consented visit is tracked page by page, turned into the same features as the [UCI *Online Shoppers Purchasing Intention*](https://archive.ics.uci.edu/dataset/468/online) dataset, and scored by a decision tree written from scratch. When the system decides a shopper is hesitating, it opens a **gift window with a real, single-use coupon code** that is applied at checkout.

| Feature | What it does |
| --- | --- |
| **Luxury storefront** | Catalog, search, gift finder, product pages with engraving and gift notes, bag and idempotent checkout. |
| **Consent-first tracking** | Opt-in sessions record page views, time on page, and interactions; nothing is collected before consent. |
| **In-house ML model** | CART decision tree (entropy, depth 8) implemented from scratch, served by Django from a versioned artifact. |
| **Model-driven coupons** | Hesitant shoppers get a single-use `ABIR-XXXXXX` code, with a randomized control group to measure real uplift. |
| **Admin ML dashboard** | Training vs. live metrics, confusion matrices, calibration, session readiness, and the coupon A/B results. |
| **Explainer animations** | [Manim](Manim/) videos of the decision-tree and logistic-regression formulas. |

---

## Screenshots

<table>
  <tr>
    <td width="50%"><img src="docs/images/storefront-home.png" alt="Storefront home page" /></td>
    <td width="50%"><img src="docs/images/storefront-collection.png" alt="The holiday collection grid" /></td>
  </tr>
  <tr>
    <td align="center"><b>Storefront</b>: the ABIR winter campaign</td>
    <td align="center"><b>Collection</b>: 16 fragrances, candles and coffrets</td>
  </tr>
  <tr>
    <td width="50%"><img src="docs/images/product-page.png" alt="Product detail page" /></td>
    <td width="50%"><img src="docs/images/gift-finder.png" alt="Gift finder" /></td>
  </tr>
  <tr>
    <td align="center"><b>Product page</b>: sizes, notes, engraving, gift message</td>
    <td align="center"><b>Gift finder</b>: a guided olfactory consultation</td>
  </tr>
  <tr>
    <td width="50%"><img src="test/coupon-signin-popup.png" alt="Coupon window shown after browsing three products" /></td>
    <td width="50%"><img src="test/coupon-signin-checkout.png" alt="Checkout with the coupon applied" /></td>
  </tr>
  <tr>
    <td align="center"><b>Coupon window</b>: opened by the offer engine mid-visit</td>
    <td align="center"><b>Checkout</b>: 60% off the whole order, validated server-side</td>
  </tr>
</table>

> **Full walkthrough:** [`test/coupon-demo-signin-recording.mp4`](test/coupon-demo-signin-recording.mp4) shows a shopper signing in, browsing three products, receiving the coupon, and reaching checkout ($375.00 → **$150.00**).

---

## How it works

```mermaid
flowchart LR
    A[Shopper browses<br/>Next.js storefront] -->|opt-in events| B[(Tracking<br/>sessions & events)]
    B --> C[Feature builder<br/>store-session-v2]
    C --> D{CART<br/>decision tree}
    D -->|likely buyer| E[No coupon]
    D -->|hesitant| F{Random split}
    F -->|80%| G[Coupon window<br/>ABIR-XXXXXX]
    F -->|20%| H[Control group]
    G --> I[Checkout<br/>discount applied]
    E & H & I --> J[(Observed outcome)]
    J --> K[Admin dashboard<br/>live metrics & uplift]
```

1. **Track:** after opt-in, the storefront sends page views, durations and interactions to Django.
2. **Featurize:** the backend aggregates the visit into the 9 model inputs (page counts and durations per page group, month, visitor type, weekend).
3. **Predict:** the decision tree scores the visit *while it is still in progress*.
4. **Act:** predicted non-buyers enter a randomized coupon/control split; treated shoppers see a gift window.
5. **Learn:** the real purchase outcome is recorded and compared against predictions and between experiment arms.

### Architecture

```text
frontend/                       Next.js storefront, admin dashboard, API proxy routes
backend/config/                 Django settings, URLs, admin configuration
backend/apps/accounts/          Accounts, authentication, roles
backend/apps/catalog/           Perfume products and categories
backend/apps/cart/              Cart APIs and models
backend/apps/orders/            Checkout, order snapshots, stock handling
backend/apps/tracking/          Shopping sessions, events, feature aggregation
backend/apps/predictions/       Model loading, inference, prediction metrics
backend/apps/offers/            Coupon decisions, redemption, A/B experiment
model/decision_tree/            Saved CART artifact and reproducible training script
model/{knn,svc,logistic_regression}/  Comparison notebooks and artifacts
Manim/                          Animations of the decision-tree and logistic-regression formulas
test/                           Shopper simulation and demo recordings
docs/                           API contract, model review, roadmap, experiment protocol
docker-compose.yml              PostgreSQL, Django, cleanup worker, frontend
```

The Next.js API routes proxy browser requests to Django. Django owns authentication, catalog and order rules, tracking persistence, model inference and admin metrics. Inference is kept separate from notebook and training code: Django loads the serialized artifact and never trains during a request.

---

## Quick start

**Prerequisites:** Docker with Docker Compose.

```sh
# 1. Configure: set DJANGO_SECRET_KEY, the DB password and admin credentials
cp .env.example .env

# 2. Build and start everything
docker compose up --build

# 3. First run only: create the administrator (password read from ADMIN_PASSWORD)
docker compose exec web sh -c 'python manage.py createsuperuser --noinput --username "$ADMIN_USERNAME" --email "$ADMIN_EMAIL"'
```

On startup, Compose seeds the 16 bundled demo products and their categories if the catalog is empty. Existing catalog data is never overwritten. Superusers receive the application `ADMIN` role.

| Service | Address |
| --- | --- |
| Storefront | <http://localhost:3000> |
| Admin dashboard | <http://localhost:3000/admin/> |
| API | <http://localhost:8000/api/> |
| API documentation (OpenAPI) | <http://localhost:8000/api/docs/> |
| Django admin | <http://localhost:8000/> (redirects to `/admin/`) |
| PostgreSQL | `localhost:5432` |

Stop with `docker compose down`. Data persists in the `postgres_data` volume; `docker compose down -v` deletes it.

<details>
<summary><b>Deploying on a cloud VM</b></summary>

<br/>

Open ports 3000 and 8000 in the VM firewall or security group. Compose adds `PUBLIC_IP` (default `145.241.175.207`) to Django's allowed hosts; change it in `.env` if the IP changes, and add any domain name to `ALLOWED_HOSTS`. Use `http://<VM-IP>:3000/admin/` for the application dashboard and `http://<VM-IP>:8000/` for Django admin. If the database already has visible products, the automatic seed leaves it alone; add products through the dashboard instead.

The storefront calls same-origin Next.js API routes, which proxy to Django over the Compose network. `CORS_ALLOWED_ORIGINS` controls any direct browser-to-API integration.

</details>

---

## Coupon offers

`backend/apps/offers` turns the model's classification into one customer-facing action: a coupon window.

1. While a consented visitor browses, the storefront calls `POST /api/offers/sessions/{id}/evaluate/` (with `X-Session-Token`) after page changes, at most every few seconds.
2. Once the visit reaches `OFFER_MIN_PRODUCT_VIEWS` product views and every model input is available, the server scores the visit so far. **The decision is made once per session and never changes.**
3. Predicted buyers get no coupon (`NOT_TARGETED`). Predicted non-buyers are randomly assigned: `OFFER_CONTROL_SHARE` to `CONTROL` (no coupon) and the rest to `TREATMENT`, which receives a single-use `ABIR-XXXXXX` code for `OFFER_PERCENT_OFF`% off, valid for `OFFER_VALID_HOURS`.
4. The shopper sees the gift window; the code is saved in the bag and applied at checkout. **The shopper never sees the model score or their experiment group.**
5. `POST /api/orders/checkout/` accepts `coupon_code`. The server validates owner, expiry and single use inside the checkout transaction, then stores `subtotal`, `discount_amount`, `coupon_code` and `total` on the order. The discount applies to the whole order. `POST /api/offers/coupons/validate/` lets checkout preview a code.

The **Coupon experiment** panel on the Django admin home compares purchase rates between the coupon and control groups (finished visits only). Wait for at least 100 finished visits per group before drawing conclusions.

| Setting | Default | Meaning |
| --- | ---: | --- |
| `OFFER_ENABLED` | `True` | Stop new offers with `False`; existing codes stay valid until they expire. |
| `OFFER_PERCENT_OFF` | `10` | Discount on the whole order (1–90). |
| `OFFER_CONTROL_SHARE` | `0.2` | Share of predicted non-buyers kept as a no-coupon control group. |
| `OFFER_MIN_PRODUCT_VIEWS` | `2` | Product views needed before a decision is made. |
| `OFFER_VALID_HOURS` | `24` | Lifetime of a coupon code. |
| `OFFER_DEMO_MODE` | `False` | Every visitor who reaches `OFFER_MIN_PRODUCT_VIEWS` gets a coupon, whatever the model predicts. The model still scores the visit when it can; these offers are tagged `+demo` and excluded from the experiment results. |

> **Live demo preset:** `OFFER_DEMO_MODE=True`, `OFFER_PERCENT_OFF=60`, `OFFER_MIN_PRODUCT_VIEWS=3`. The gift window then opens on the third product page, as in the recording above.

> **Note:** The in-session decision applies a completed-session model to a partial visit. The shopper simulation in `test/` shows that early in a visit the model gives almost everyone a low purchase probability, so most eligible visitors enter the coupon/control split. The comparison stays valid, but targeting is weak until the model is retrained on store outcomes.

---

## The model

### Active artifact

| | |
| --- | --- |
| **Algorithm** | CART decision tree implemented from scratch: entropy splits, max depth 8, min leaf size 5, threshold `0.5` |
| **Artifact** | `model/decision_tree/tracker_compatible_model.pkl` (mounted read-only at `/ml-model/…` in Docker) |
| **Version** | `cart-store-session-v2-entropy-d8` |
| **Feature contract** | `store-session-v2` |
| **Training data** | [UCI Online Shoppers Purchasing Intention](https://archive.ics.uci.edu/dataset/468/online), balanced with SMOTE (`model/scriptSMOTE.py`) |
| **Runtime** | `backend/apps/predictions/inference.py` |
| **Retrain** | `python model/decision_tree/train_tracker_model.py` (needs `numpy`, `pandas`, `scikit-learn`) |

**Model inputs, in order:**

```text
Administrative           Informational            ProductRelated
Administrative_Duration  Informational_Duration   ProductRelated_Duration
Month                    VisitorType              Weekend
```

The storefront has no honest equivalent for the dataset's revenue-attributed `PageValues`, special-day calendar, or numeric OS/browser/region/traffic codes, so these are excluded rather than filled with guesses.

<details>
<summary><b>Why <code>BounceRates</code> and <code>ExitRates</code> were removed in v2</b></summary>

<br/>

Their values depend on how many pages a visit contains. The UCI site averages about 30 product pages per visit and this store far fewer, so store exit rates (about 0.09) fall outside the range the tree learned (0.02–0.03), and v1's first split was `ExitRates ≤ 0.040`. Without them the model also needs no completed-session history before it can score a visit. Both rates are still computed and shown as diagnostics; only `feature_order` is passed to inference.

</details>

### Held-out benchmark

Trained on the balanced training file, evaluated on an untouched, naturally imbalanced holdout of **2,466 sessions**:

| Metric | Result | | Confusion matrix | Predicted no | Predicted yes |
| --- | ---: | --- | --- | ---: | ---: |
| Accuracy | **69.5%** | | **Actual no** | 1,508 | 576 |
| Precision | 26.4% | | **Actual yes** | 175 | 207 |
| Recall | **54.2%** | | | | |
| F1 | 35.5% | | | | |
| Specificity | 72.4% | | | | |
| Purchase rate (test) | 15.5% | | | | |

The previous 11-input v1 tree scored 65.3% accuracy, 25.9% precision, 66.8% recall and 37.4% F1 on the same holdout. Logistic regression, KNN and SVC comparison notebooks live in `model/`.

> **Note:** This is a general online-shopping benchmark, not ABIR production performance. The admin dashboard keeps saved training metrics and live store metrics separate. Recheck test metrics and the decision threshold before deploying a replacement artifact.

### Prediction readiness

A consented session can be scored while active once its page-view and duration telemetry exists; no store history is required. Missing inputs are never replaced with invented zeros.

| State | Meaning | HTTP |
| --- | --- | :-: |
| `WAITING_FOR_SESSION_DATA` | Session active, telemetry not yet arrived | `409` |
| `INCOMPLETE_SESSION_DATA` | Required page views or durations missing | `409` |
| `READY` | All inputs available | `200` |
| `OUTCOME_ALREADY_RECORDED` | Outcome known; hindsight prediction blocked | `409` |
| `MODEL_UNAVAILABLE` | Artifact could not be loaded | `503` |

<details>
<summary><b>Tracking settings</b></summary>

<br/>

| Setting | Default | Meaning |
| --- | ---: | --- |
| `TRACKING_SESSION_TIMEOUT_MINUTES` | 30 | Inactivity before abandoned sessions are finalized by the cleanup worker. |
| `TRACKING_MIN_BOUNCE_RATE_SESSIONS` | 10 | Diagnostic only: prior completed sessions needed before the bounce rate is shown. |
| `TRACKING_MIN_EXIT_RATE_PAGE_VIEWS` | 10 | Diagnostic only: prior page views needed before the exit rate is shown. |

</details>

---

## Admin dashboard

The admin ML tab at `/admin/` shows:

- **Model card:** availability, version, family, required inputs, tree depth and decision threshold.
- **Training metrics:** held-out results and confusion matrix.
- **Live metrics:** accuracy, precision, recall, F1, specificity, mean purchase probability, Brier score, calibration bands and consecutive 30-day summaries for predictions with known outcomes.
- **Sessions:** totals, known outcomes, stored predictions, feature vectors, readiness and recent predictions.
- **Suggested next steps** per prediction (admin guidance only):
  - *Predicted purchase, outcome pending:* make checkout, delivery and returns information easy to find; no automatic discount.
  - *No purchase signal, outcome pending:* keep browsing self-guided, without an interruptive prompt.
  - *Purchase recorded:* no conversion nudge; use the session for evaluation.
  - *No purchase recorded:* use it for evaluation; no follow-up without customer opt-in.

Predictions are estimates, not facts about a customer. They are never used to hide products or send unsolicited marketing; the coupon window is the only customer-facing action.

---

## API reference

Protected requests use `Authorization: Bearer <access-token>`. Interactive documentation is served at `/api/docs/`.

| Area | Routes | Notes |
| --- | --- | --- |
| **Auth** | `POST /api/auth/signup/` · `POST /api/auth/login/` · `POST /api/auth/token/refresh/` · `GET /api/auth/me/` | Public sign-up creates customers; admin roles are assigned separately. |
| **Catalog** | `GET /api/categories/` · `GET /api/products/` · `GET /api/products/{id}/` | Search with `?search=`. Writes require admin. |
| **Cart** | `GET /api/cart/` · `POST /api/cart/items/` · `PATCH\|DELETE /api/cart/items/{id}/` | `custom_note` keeps engraving and gift-card details. |
| **Orders** | `POST /api/orders/checkout/` · `GET /api/orders/` · `GET /api/orders/{id}/` | Requires `Idempotency-Key`; server-side price, stock and coupon validation. |
| **Admin orders** | `PATCH /api/orders/admin/{id}/status/` | Cancellation restores stock once. |
| **Tracking** | `POST /api/tracking/sessions/` · `GET /api/tracking/sessions/` · `POST /api/tracking/events/` · `POST /api/tracking/sessions/{id}/end/` | Paginated; customers see only their own sessions. Tokens and visitor UUIDs never appear in lists. |
| **Features** | `GET /api/tracking/sessions/{id}/features/` | Feature vector and prediction readiness. |
| **Prediction** | `POST /api/predictions/sessions/{id}/predict/` | Session owner or admin. |
| **Admin ML** | `GET /api/predictions/admin/predictions/` · `GET /api/predictions/admin/model-metrics/` | Admin only. |
| **Offers** | `POST /api/offers/sessions/{id}/evaluate/` · `POST /api/offers/coupons/validate/` · `GET /api/offers/admin/experiment/` | Coupon decision, code preview, experiment results (admin). |

Event payloads, page classification, session closure and feature formulas are specified in the [tracking API contract](docs/frontend-tracking-api-contract.md).

Checkout sends an `Idempotency-Key`, so retries can never create duplicate orders or decrement stock twice. Including the tracking `session_token` links the order to its visit; the server then records the observed `revenue` outcome. Predictions are stored separately and never treated as ground truth.

---

## Testing

```sh
# Backend unit tests (offers, checkout, coupons, tracking)
docker compose exec web python manage.py test apps

# Shopper simulation: 50 synthetic shoppers through the real HTTP API (1–3 min)
bash test/run_simulation.sh
bash test/run_simulation.sh --coupon-effect 0    # A/A check: coupons change nothing
```

The simulation fills the admin dashboard (accuracy donut, coupon experiment, visitor tables). Its coupon effect is an *input*, not a measured result. See [test/README.md](test/README.md) for profiles, options and cleanup.

---

## Roadmap

The full plan and acceptance criteria are in [docs/roadmap-plan.md](docs/roadmap-plan.md).

- [x] Consent boundary: opt-in gates sessions, visitor IDs, events and features; withdrawal supported
- [x] Backend commerce: catalog, cart, guest-cart reconciliation, idempotent checkout, stock validation
- [x] Customer visit history on the account page, separating outcomes from estimates
- [x] Store-evaluation dashboard: thresholds, Brier score, calibration, coverage, 30-day summaries
- [x] Coupon experiment with randomized control ([protocol](docs/strategy-experiment-protocol.md))
- [ ] End-to-end acceptance run of commerce and telemetry against the full stack
- [ ] Accumulate consented store outcomes, then retrain and validate on ABIR shoppers
- [ ] Report coupon uplift once each arm has 100+ finished visits

### Known limitations

- Live metrics stay empty or noisy until enough predictions with completed outcomes accumulate.
- UCI visits are much longer than ABIR visits (about 29 product pages per buyer), and the simulation shows the model under-predicts store buyers. Retrain on store outcomes once enough exist.
- In-session scores use partial telemetry and have not been validated on partial sessions; treat them as an exploratory signal.

---

## Privacy and operations

- Secrets live in `.env`. Never commit `.env`, passwords, JWTs or session tokens.
- Analytics starts only after explicit opt-in. Visitor UUIDs are HMAC'd server-side and events are accepted only for sessions with active consent. Withdrawal stops new collection.
- Event paths and metadata carry no names, emails, raw search text or other unnecessary personal data. Region is not sent; timezone is disclosed in the consent prompt.
- The model artifact and its feature contract are versioned together. Deploy only an artifact whose contract matches backend inference.
- A periodic cleanup worker closes inactive sessions and finalizes non-purchase outcomes.

---

## Owners

<table>
  <tr>
    <td align="center" width="200">
      <a href="https://github.com/nj-ysf">
        <img src="https://github.com/nj-ysf.png" width="100" alt="nj-ysf" /><br/>
        <b>nj-ysf</b>
      </a>
    </td>
    <td align="center" width="200">
      <a href="https://github.com/abdelhadielmoujibi">
        <img src="https://github.com/abdelhadielmoujibi.png" width="100" alt="abdelhadielmoujibi" /><br/>
        <b>abdelhadielmoujibi</b>
      </a>
    </td>
  </tr>
</table>

---

<div align="center">

<img src="frontend/public/images/editorial/abir-art-of-wrapping.png" alt="ABIR art of wrapping" width="70%" />

<sub><b>ABIR · Haute Parfumerie</b>: a machine-learning project built with Next.js, Django and a hand-written decision tree.<br/>ABIR is a fictional brand created for this project.</sub>

</div>
