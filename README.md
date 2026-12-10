<p align="center">
  <img src="bizops-banner.png" alt="BizOps ERP by Zippee" width="100%">
</p>

<p align="center">
  <b>One home for every Zippee operations dashboard: a single sign-in, with access you control.</b>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Cloudflare-Pages-F38020?style=for-the-badge&logo=cloudflare&logoColor=white" alt="Cloudflare Pages">
  <img src="https://img.shields.io/badge/Database-D1-F38020?style=for-the-badge&logo=sqlite&logoColor=white" alt="Cloudflare D1">
  <img src="https://img.shields.io/badge/JavaScript-Vanilla-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black" alt="Vanilla JS">
  <img src="https://img.shields.io/badge/Build%20step-None-10B981?style=for-the-badge" alt="No build step">
  <img src="https://img.shields.io/badge/Cost-Free%20tier-6366F1?style=for-the-badge" alt="Free tier">
</p>

<p align="center">
  <a href="#-features">Features</a> •
  <a href="#-screenshots">Screenshots</a> •
  <a href="#-deploy-in-5-minutes">Deploy</a> •
  <a href="#-adding-dashboards">Add dashboards</a> •
  <a href="#-sharing-access">Share access</a> •
  <a href="#-faq">FAQ</a>
</p>

---

## ✨ Features

| | |
|---|---|
| 🗂️ **All dashboards in one place** | Every tracker appears as a colourful card with its own icon, plus search and category filters. |
| ➕ **Add dashboards in seconds** | Paste a link, choose an icon and colour, and it's live. No code changes or redeploy needed. |
| 🔐 **Built-in login** | Email and password sign-in. Passwords are stored hashed and sessions use secure cookies. |
| 👥 **Per-person access** | Give each person *selected dashboards*, *all dashboards*, or *admin* rights. |
| 🚫 **Instant block** | Turn someone off and they're signed out everywhere immediately. |
| 🛡️ **Protected hosting** | Dashboards placed in `public/apps/` can only be opened by people you've given access, even with the direct link. |
| 🏷️ **Categories** | Group dashboards as Finance, IT, Facilities and so on. Categories become filters and sidebar sections automatically. |
| 📱 **Works on any device** | Responsive layout for desktop, tablet and phone. |
| ☁️ **100% Cloudflare** | Pages + Functions + D1. One repo, no other services, and it fits in the free tier. |

---

## 📸 Screenshots

### Home: all your dashboards
<img src="bizops-home.png" alt="Home page" width="100%">

### Sign in
<img src="bizops-login.png" alt="Login page" width="100%">

<table>
  <tr>
    <td width="50%"><b>➕ Add a dashboard</b><br><img src="bizops-add-dashboard.png" alt="Add dashboard"></td>
    <td width="50%"><b>👤 Add a user &amp; choose access</b><br><img src="bizops-add-user.png" alt="Add user"></td>
  </tr>
  <tr>
    <td width="50%"><b>🗂️ Manage dashboards</b><br><img src="bizops-manage-dashboards.png" alt="Manage dashboards"></td>
    <td width="50%"><b>👥 Manage people</b><br><img src="bizops-users.png" alt="Manage users"></td>
  </tr>
  <tr>
    <td width="50%"><b>🖥️ Dashboard opened inside BizOps</b><br><img src="bizops-viewer.png" alt="Dashboard viewer"></td>
    <td width="50%" align="center"><b>📱 Mobile</b><br><img src="bizops-mobile.png" alt="Mobile view" width="260"></td>
  </tr>
</table>

---

## 🧭 How it works

```mermaid
flowchart LR
    U([👤 User]) --> L[🔐 Login page]
    L -->|email + password| F{{⚙️ Cloudflare Functions<br/>login check}}
    F --> H[🏠 Home<br/>dashboard cards]
    F <--> DB[(🗄️ D1 database<br/>users · dashboards · access)]
    H -->|allowed only| E[🌐 External dashboards<br/>any link]
    H -->|allowed only| A[🛡️ /apps/ dashboards<br/>login-protected]
    Admin([🛠️ Admin]) --> M[Manage &amp; access]
    M --> DB
```

---

## 🚀 Deploy in 5 minutes

> Everything happens in the Cloudflare dashboard. You don't need to install anything.

### 1️⃣ Create the Pages project
**Workers & Pages → Create → Pages → Connect to Git** → select this repo.

| Setting | Value |
|---|---|
| Framework preset | `None` |
| Build command | *(leave empty)* |
| Build output directory | `public` |

Click **Save and Deploy**. The first visit shows a *"Setup needed"* page. That's expected.

### 2️⃣ Create the database
**Storage & Databases → D1 → Create** → name it `bizops-db`.
The tables are created automatically, so you don't need to run any SQL.

### 3️⃣ Connect the database
Your Pages project → **Settings → Bindings → Add → D1 database**

| Variable name | Database |
|---|---|
| `DB` | `bizops-db` |

### 4️⃣ Set your admin login
Your Pages project → **Settings → Variables and Secrets → Add**

| Name | Value | Type |
|---|---|---|
| `ADMIN_EMAIL` | your email | Text |
| `ADMIN_PASSWORD` | a strong password | 🔒 **Secret** |
| `ADMIN_NAME` *(optional)* | `Manish Bhakuni` | Text |

### 5️⃣ Redeploy and sign in
**Deployments → ⋯ → Retry deployment**, then open your `*.pages.dev` link and sign in. 🎉

> 💡 **Tip:** add a custom domain such as `bizops.yourcompany.com` under **Custom domains**.

---

## ➕ Adding dashboards

Go to **Manage & access → Dashboards → Add dashboard**, or click the **+ Add a dashboard** card on the home page.

| Your dashboard is… | What to enter in **Link** |
|---|---|
| 🌐 Hosted anywhere else (another Pages site, Looker Studio, Power BI, Google Sheets…) | Its full URL, e.g. `https://license-tracker.pages.dev` |
| 🛡️ A static HTML dashboard you want **inside** BizOps, behind its login | Copy its files to `public/apps/<name>/`, push to GitHub, then enter `/apps/<name>/` |

Then pick an **icon** (50+ built in, or any name from [lucide.dev/icons](https://lucide.dev/icons)), a **colour**, and an optional **category**. That's all.

> 🔒 **Why use `/apps/`?** A dashboard on its own public URL can be opened by anyone who has the link.
> Inside `/apps/`, BizOps checks the login and access on **every** request. See `public/apps/sample/` for an example.

---

## 👥 Sharing access

**Manage & access → Users → Add user**

1. ✉️ Enter their **email** and **name**.
2. 🪄 Click **Generate** to create a password.
3. 🎚️ Choose an access level:

| Level | What they get |
|---|---|
| 📋 **Selected dashboards** | Only the dashboards you tick |
| ♾️ **All dashboards** | Every dashboard, including ones you add later |
| 🛠️ **Admin** | Everything, plus they can manage dashboards and users |

4. 📋 Copy the login details BizOps shows you and send them to the person.

People can change their own password with the 🔑 icon in the sidebar. If someone forgets theirs, click **Edit** on their row and set a new one.

---

## 🗂️ Project structure

```
bizops-erp/
├── 📁 public/                  ← the website Cloudflare serves
│   ├── index.html              🏠 home: all dashboards
│   ├── login.html              🔐 sign-in page
│   ├── view.html               🖥️ opens a dashboard inside BizOps
│   ├── admin.html              🛠️ Manage & access (admins only)
│   ├── _headers                🛡️ security headers
│   ├── 📁 apps/                🔒 dashboards hosted inside BizOps
│   │   └── sample/index.html
│   └── 📁 assets/              🎨 logo, styles, shared script
├── 📁 functions/
│   ├── _middleware.js          🚦 login check on every page
│   └── api/[[path]].js         ⚙️ login, users and dashboards API
├── 📁 lib/
│   └── core.js                 🔑 sessions, password hashing, database setup
```

> ⚠️ Keep the file name `functions/api/[[path]].js` **exactly** as it is, square brackets included.

---

## 🎨 Customising

| What | Where |
|---|---|
| 🖼️ Logo | `bizops-zippee-logo.png` |
| 🏷️ App name and "Made by" | top of `public/assets/app.js` (`BRAND`) |
| 🎨 Colours and fonts | top of `public/assets/styles.css` |

---

## 💻 Run locally (optional)

```bash
npx wrangler pages dev public --d1 DB=bizops-local \
  --binding ADMIN_EMAIL=you@company.com \
  --binding ADMIN_PASSWORD=changeme123
```
Open **http://localhost:8788**

---

## ❓ FAQ

<details>
<summary><b>I see "Setup needed" after deploying</b></summary>

The `DB` binding or the `ADMIN_EMAIL` / `ADMIN_PASSWORD` variables are missing. Add them (steps 3️⃣ and 4️⃣), then **redeploy**. Settings only apply after a new deployment.
</details>

<details>
<summary><b>How do I change the main admin's password?</b></summary>

Edit `ADMIN_PASSWORD` in **Settings → Variables and Secrets**, then redeploy. The main admin account always has full access and can't be locked out from inside the app.
</details>

<details>
<summary><b>A dashboard shows a blank area inside BizOps</b></summary>

Some websites refuse to be shown inside another page. Use the **Open in new tab** button. It always works.
</details>

<details>
<summary><b>Can I add another admin?</b></summary>

Yes. Edit the person and set their access level to **Admin**.
</details>

<details>
<summary><b>Is it secure?</b></summary>

Passwords are hashed with PBKDF2 (100,000 rounds). Sessions are signed, HttpOnly cookies that last 7 days. Turning a user off or resetting their password signs them out everywhere. Every page and API call checks the login on the server.
</details>

<details>
<summary><b>What does it cost?</b></summary>

Cloudflare Pages, Functions and D1 free tiers are more than enough for an internal portal.
</details>

---

<p align="center">
  <img src="bizops-zippee-logo.png" alt="Zippee" height="28"><br>
  <sub>Made with ❤️ by <b>Manish Bhakuni</b></sub>
</p>
