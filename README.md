# ResumePro 🚀

A fully static resume builder — no backend, no server. Deployable on GitHub Pages.

## Tech Stack
- Pure HTML + CSS + Vanilla JS
- [jsPDF](https://github.com/parallax/jsPDF) — client-side PDF generation
- [Razorpay Checkout.js](https://razorpay.com/docs/payments/payment-gateway/web-integration/standard/) — client-side payment

---

## 🚀 Deploy to GitHub Pages

### Step 1 — Create a GitHub repo
1. Go to github.com → New repository
2. Name it `resume-pro` (or anything)
3. Set it to **Public**

### Step 2 — Push this code
```bash
git init
git add .
git commit -m "Initial commit"
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/resume-pro.git
git push -u origin main
```

### Step 3 — Enable GitHub Pages
1. Go to your repo → **Settings** → **Pages**
2. Under **Source**, select **GitHub Actions**
3. That's it — the workflow in `.github/workflows/deploy.yml` will auto-deploy on every push

### Step 4 — Add your Razorpay Key
Open `builder.html` and find this line near the top of the `<script>` tag:

```js
const RAZORPAY_KEY = 'rzp_test_XXXXXXXXXXXXXXXX';
```

Replace with your actual **Razorpay Key ID** from your [Razorpay Dashboard](https://dashboard.razorpay.com/app/keys).

- Use `rzp_test_...` for testing
- Use `rzp_live_...` for production

> ✅ The Key ID is safe to put in frontend code — it's public by design.
> ❌ Never put your Key SECRET in frontend code.

---

## 📁 File Structure

```
/
├── index.html              # Landing page
├── builder.html            # Resume builder (form + payment + PDF)
├── .github/
│   └── workflows/
│       └── deploy.yml      # Auto-deploy to GitHub Pages
└── README.md
```

---

## ⚠️ Known Limitation

For full payment verification (webhook + server-side order creation), you'd need a backend.
This static version uses Razorpay's client-side checkout which is suitable for low-volume use.
For production scale, pair this frontend with a small backend on Railway or Render.
