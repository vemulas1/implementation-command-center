# Implementation Command Center

A customer-facing portal prototype for the Auditoria Professional Services team — one place for
customers and PS to drive an implementation, instead of email back-and-forth.

It is a single self-contained `index.html` (React + Tailwind loaded from CDN, no build step).

## What's inside

- **Login** with two roles (PS Admin and Customer) and demo credentials.
- **PS Admin** — portfolio dashboard, and per-customer:
  - **Customer Profile** — pick ERP / mailbox / products / SSO and the documentation, tasks, and benchmarking modules render from it.
  - **Project Plan** — upload an Excel plan; it's parsed in the browser and rendered (sprint-based or flat formats).
  - **Schedule** — propose meeting times; the customer accepts or counter-proposes.
  - **Issues & ERs** — triage bugs and enhancement requests; advance status; add an internal tracking ref.
- **Customer view** — read-only command center: progress, timeline (incl. the uploaded plan), action items, schedule, issues/ERs, documents, team.

## Demo logins

| Role      | Email                     | Password      |
|-----------|---------------------------|---------------|
| PS Admin  | `sandeep@auditoria.ai`    | `admin123`    |
| Customer  | `ap@netflix.com`          | `customer123` |

(Tap-to-fill buttons are on the sign-in screen.)

## View locally

Just open `index.html` in a browser — or serve it:

```
python3 -m http.server 8000
# then open http://localhost:8000
```

Needs an internet connection (it loads React and Tailwind from a CDN).

## Deploy on GitHub Pages

1. Create a new repository and add `index.html` (and this README).
2. **Settings → Pages → Source → Deploy from a branch → `main` / root → Save**.
3. After ~1 minute the site is live at `https://<your-username>.github.io/<repo-name>/`.

## Important notes (please read)

- **This page is public.** Anyone with the URL can open it and read its source. Keep it to
  **test / dummy data only** while it's hosted on GitHub Pages — do not put real customer data here.
- **The login is decorative.** It's a client-side check; it demonstrates the experience but does not
  secure anything.
- **It stores nothing.** Data lives only in the browser session and resets on refresh, and is not
  shared between users. This is a single-user **walkthrough of the UI**, not a shared live pilot.
- For a real, secure, multi-user pilot (real login + data shared between PS and the customer),
  the static site needs a data/auth layer behind it (e.g. Firebase Auth + Firestore).
