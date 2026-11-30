# Snapchat Ads Automation Tool

![Header](https://capsule-render.vercel.app/api?type=waving&color=0:FFFC00,100:000000&height=220&section=header&text=Snapchat%20Ads%20Automation%20Tool&fontSize=50&fontColor=ffffff&animation=twinkling&fontAlignY=35&desc=Scale%20Your%20Campaigns%20Without%20Losing%20Your%20Mind&descAlignY=55&descSize=20)

<div align="center">

![Version](https://img.shields.io/badge/version-3.8.0-000000?style=for-the-badge&logo=git&logoColor=white)
![Downloads](https://img.shields.io/badge/downloads-95.8K-FFFC00?style=for-the-badge&logo=download&logoColor=black)
![License](https://img.shields.io/badge/license-MIT-FFD700?style=for-the-badge&logo=opensourceinitiative&logoColor=black)
![Platform](https://img.shields.io/badge/platform-web%20%7C%20api-00E676?style=for-the-badge&logo=snapchat&logoColor=black)

</div>

---

## 🚀 Scale Your Snapchat Ads

Snapchat is a marketing powerhouse, especially for brands targeting Gen Z and Millennials. With over 750 million monthly active users, it offers incredible reach. But the Snapchat Ads Manager is a nightmare. It is slow, clunky, and lacks the sophisticated automation features found in Google or Facebook Ads.

**Snapchat Ads Automation Tool** is a powerful, open-source platform designed to solve this problem. It connects directly to the Snapchat Marketing API and provides a suite of automation features that will save you hours of manual work.

This repository includes a **Bulk Campaign Creator**, a **Dynamic Creative Optimizer**, and a **Real-Time Budget Allocator**. You can create hundreds of ad variations, automatically pause underperforming ads, and shift budget to the top performers, all without touching the Ads Manager. It is the ultimate tool for performance marketers and agencies.

---


<img width="1672" height="941" alt="a74b5222-a7ea-4888-a4ad-7fdaf5e10686" src="https://github.com/user-attachments/assets/39f00248-c745-439e-ab91-164dfcad8c35" />


## 🏗️ The Three Layers Of Automation

We have structured the tool to cover every aspect of campaign management.

| Layer | Description | Technology |
| :--- | :--- | :--- |
| **Campaign Builder** | Bulk create campaigns from a CSV file | Snapchat API, Node.js |
| **Creative Optimizer** | Automatically rotate and pause underperforming ads | Python, Pandas |
| **Budget Allocator** | Shift budget to the best-performing ad sets | Redis, Cron Jobs |

---

## ✨ Core Features & Capabilities

| Feature | Description |
| :--- | :--- |
| **Bulk Campaign Creation** | Upload a CSV to create hundreds of ads at once |
| **Dynamic Creative Rotation** | Automatically swap creatives to prevent ad fatigue |
| **Rule-Based Automation** | Pause, scale, or duplicate campaigns based on KPIs |
| **Real-Time Monitoring** | A beautiful dashboard with live performance metrics |
| **A/B Testing Framework** | Easily set up and analyze split tests |
| **Open Source** | Fully transparent, no hidden fees, and free to use |

---

<div align="center">

### 🔗 Ready to automate your ads?

[![Get Tool](https://img.shields.io/badge/🚀_GET_TOOL-000000?style=for-the-badge&logoColor=white)](https://share.google/n5L6WHdl3UyXyGBnL)

</div>

---

## ⚙️ Quick Setup

You will need Node.js 18+ and a Snapchat Marketing API key.

```bash
# Step 1: Clone the repository
git clone https://github.com/your-username/snapchat-ads-automation-tool.git

# Step 2: Install dependencies
npm install

# Step 3: Configure your API key
cp .env.example .env
# Add your SNAPCHAT_CLIENT_ID and SNAPCHAT_CLIENT_SECRET

# Step 4: Start the automation server
npm start
```

Once the server is running, open the dashboard at `http://localhost:3000`. You can connect your Snapchat ad account, import your existing campaigns, and start creating automation rules.

---

<div align="center">

### ⚙️ Need a detailed configuration guide?

[![Setup Guide](https://img.shields.io/badge/📖_VIEW_SETUP_GUIDE-FFFC00?style=for-the-badge&logoColor=black)](https://share.google/n5L6WHdl3UyXyGBnL)

</div>

---

## 🧠 Under The Hood: The Marketing API

How does the tool automate your ads? It uses the **Snapchat Marketing API**.

The API is a RESTful interface that allows you to programmatically manage your ad account. You can create campaigns, ad squads, and ads. You can also fetch performance metrics like impressions, clicks, and conversions.

Our tool uses **OAuth 2.0** to authenticate with the API. It stores your access token securely and refreshes it automatically. It then uses a series of **Cron Jobs** to run your automation rules every 15 minutes. For example, it might check if an ad has a CPA (Cost Per Acquisition) higher than $50, and if so, pause it automatically.

---

## 🛠️ Tech Stack

<div align="center">

![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB)
![Redis](https://img.shields.io/badge/Redis-DC382D?style=flat-square&logo=redis&logoColor=white)
![Snapchat](https://img.shields.io/badge/Snapchat_API-FFFC00?style=flat-square&logo=snapchat&logoColor=black)
![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)

</div>

---

## 🤝 Community & Contributing

We believe that marketing automation should be accessible to everyone, not just enterprise agencies. If you have added a new automation rule, improved the UI, or found a bug in the API integration, we welcome your contributions!

1. **Fork** the repository.
2. **Create** your feature branch (`git checkout -b feature/new-rule`).
3. **Commit** your changes (`git commit -m 'Add new rule'`).
4. **Push** to the branch (`git push origin feature/new-rule`).
5. **Open** a Pull Request.

Please read our `CONTRIBUTING.md` for detailed coding standards and testing requirements. We also have an active Discord server where you can share your campaign strategies, ask for help with the API, and discuss the latest trends in social media advertising.

---

## 📬 Contact & Support

- 💬 **Discussions:** Join the conversation in the GitHub Discussions tab.
- 🐛 **Issues:** Found a bug? Let us know via the Issues tracker.
- 📧 **Email:** Reach out directly at support@snapchat-ads.dev.

---

<div align="center">

### ⭐ If this tool scales your campaigns, give it a star! ⭐

[![Star](https://img.shields.io/badge/⭐_STAR_THIS_REPO-FFD700?style=for-the-badge&logo=github&logoColor=black)](https://github.com/your-username/snapchat-ads-automation-tool)

---

### 🚀 Start automating today

[![Get Started](https://img.shields.io/badge/🚀_GET_STARTED_GUIDE-00E676?style=for-the-badge&logoColor=black)](https://share.google/n5L6WHdl3UyXyGBnL)

<sub>Crafted with precision and ❤️ by the Snapchat Ads Automation community</sub>

![Footer](https://capsule-render.vercel.app/api?type=waving&color=0:000000,100:FFFC00&height=120&section=footer)

</div>