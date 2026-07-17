# PaymentSystem UI — Course Enrollment Checkout

A lightweight, framework-free frontend for a course enrollment/checkout page ("SkillSpring"), integrated with **Razorpay** for payments. It is the **UI layer only** — it is designed to talk to a Spring Boot backend (not included in this repo) that creates/verifies Razorpay orders and publishes a Kafka event to trigger an email confirmation.

---

## 1. What this project does

Students can:
1. Enter their name and email.
2. Browse a list of courses (title, description, duration, level, price).
3. Click **Pay now** on a course to open the Razorpay checkout popup.
4. Complete payment in Razorpay's test/live mode.
5. See a status message once payment is verified by the backend.

The page also visually communicates the backend pipeline to the user:

```
Student → Razorpay → Kafka → Email
```

i.e. after a successful payment, the backend is expected to verify it and publish a Kafka event that a downstream notification service consumes to send a confirmation email.

---

## 2. Tech stack

| Layer | Technology |
|---|---|
| Markup | HTML5 |
| Styling | Plain CSS3 (custom properties/variables, CSS Grid, Flexbox, no framework) |
| Behavior | Vanilla JavaScript (ES6+: `fetch`, `async/await`, template literals) |
| Payments | [Razorpay Checkout.js](https://checkout.razorpay.com/v1/checkout.js) (loaded via CDN `<script>` tag) |
| Backend (expected, **not included**) | Java Spring Boot REST API |
| Messaging (expected, **not included**) | Apache Kafka |
| Notifications (expected, **not included**) | Email service consuming Kafka events |

No build tools, bundlers, or package managers are used — it's static files that can be served as-is.

---

## 3. Project structure

```
PaymentSystem_UI-main/
└── UI/
    ├── index.html   # Page markup: header, hero section, student form, course list, summary panel
    ├── style.css    # All styling (layout, theme colors, responsive breakpoints)
    └── app.js       # All client-side logic (API calls, rendering, Razorpay integration)
```

---

## 4. How it works (data flow)

`app.js` talks to a backend expected at:

```js
const API_BASE_URL = "http://localhost:8080/api";
```

### On page load (`init()`)
- `GET /api/config` → expects `{ razorpayKeyId: string }`
- `GET /api/courses` → expects an array of:
  ```json
  {
    "id": "java-spring",
    "title": "...",
    "description": "...",
    "amountInPaise": 49900
  }
  ```
  (`id` values `java-spring`, `kafka-basics`, `fullstack-web` get special badge/color styling via a hardcoded `courseDetails` map in `app.js`; any other id falls back to generic styling.)

### When a student clicks "Pay now"
1. Client-side validation of the student form (`reportValidity()`).
2. `POST /api/payments/orders` with `{ studentName, email, courseId }`
   → backend expected to create a Razorpay Order and respond with:
   ```json
   {
     "orderId": "...",
     "amountInPaise": 49900,
     "currency": "INR",
     "keyId": "...",
     "courseTitle": "...",
     "studentName": "...",
     "email": "..."
   }
   ```
3. Razorpay Checkout popup opens using that order data.
4. On successful payment, Razorpay's `handler` callback fires with `razorpay_order_id`, `razorpay_payment_id`, `razorpay_signature`.
5. `POST /api/payments/verify` is called with those signature fields plus student/course details
   → backend expected to verify the Razorpay signature (HMAC using the Razorpay secret), then **publish a Kafka message** to a topic (UI implies `course-enrollment-notifications`) so a separate consumer service can send the confirmation email.
6. UI shows: *"Payment verified. Email notification event sent to Kafka."*

### Error handling
- Failed fetches or non-2xx responses throw, and the message is shown in the status bar (`statusMessage`) with an `error` style class.
- The "Pay now" button is disabled while a request is in flight.

---

## 5. What is NOT included in this repo

This zip contains the UI only. To make the checkout actually function, you need to separately build/run:

- A **Spring Boot** REST API exposing:
  - `GET /api/config`
  - `GET /api/courses`
  - `POST /api/payments/orders`
  - `POST /api/payments/verify`
- **Razorpay** account/API keys (test mode key id + secret)
- A **Kafka** broker + a producer in the backend that publishes to an enrollment-notification topic
- A **notification/email service** that consumes that Kafka topic and sends the confirmation email

Without these, the page will load but get stuck on "Loading courses..." (config/courses calls will fail) and payments cannot be created.

---

## 6. How to run (frontend only)

Because the JS uses `fetch`, you should serve the files over HTTP rather than opening `index.html` directly via `file://`.

### Option A — Python
```bash
cd PaymentSystem_UI-main/UI
python3 -m http.server 5500
```
Then open **http://localhost:5500**

### Option B — Node (`npx serve`)
```bash
cd PaymentSystem_UI-main/UI
npx serve -l 5500
```

### Option C — VS Code Live Server extension
Open the `UI` folder in VS Code and click "Go Live".

> ⚠️ You must also have the backend (Spring Boot API) running at `http://localhost:8080` (or update `API_BASE_URL` in `app.js` to point elsewhere) for the page to load courses and process payments. If you're calling a deployed backend instead of localhost, also update the `<script src="https://checkout.razorpay.com/v1/checkout.js">` key usage to match that backend's `keyId`.

---

## 7. Configuration

The only configuration point in the frontend is at the top of `app.js`:

```js
const API_BASE_URL = "http://localhost:8080/api";
```

Change this to point at your backend's base URL (e.g. a deployed API) when not running locally.

---

## 8. Customizing courses / branding

- Course **data** (id, title, description, price) comes entirely from the backend's `/api/courses` response — there's no hardcoded course list in the frontend.
- Course **presentation** (badge label, duration text, level, accent gradient color) is defined per-`id` in the `courseDetails` object in `app.js`. Add an entry there matching a new course `id` to customize its card styling; otherwise it falls back to a generic green/blue gradient.
- Branding (name "SkillSpring", colors, fonts) is in `index.html` (`<title>`, header markup) and `style.css` (`:root` CSS variables like `--green`, `--blue`, `--gold`, `--coral`).

---

## 9. Security notes

- This UI only ever handles the Razorpay **key id** (public) — never a secret key. Signature verification must happen server-side, which is correctly reflected in the design (the `verify` endpoint sends the signature to the backend rather than checking it in JS).
- Currently the UI shows a "Razorpay test mode" chip in the header — remove/update this for a production deployment using live keys.
