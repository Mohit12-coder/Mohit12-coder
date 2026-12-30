# 👋 Hi, I'm Mohit Yadav

**Salesforce Developer · Apex · Lightning Web Components · REST APIs · Managed 2GP**

I build Salesforce applications for sales and insurance teams. My work spans the screens people use to manage opportunities, the Apex logic behind quote workflows, and the APIs that connect Salesforce to external systems.

[LinkedIn](https://www.linkedin.com/in/mohit-yadav-jd/) · [Email](mailto:my982508@gmail.com) · [X](https://x.com/my982508) · [Portfolio (coming soon)](https://mohit12-coder.github.io)

## ☁️ Salesforce projects

### Insurance quoting · End-to-end REST API integration

I built the **client-side and server-side integration for the entire insurance quoting module**, connecting Salesforce to an external insurance platform. Users can create, renew, and copy quotes directly in Salesforce.

- **Quote creation** — When a user creates a quote in Salesforce, the integration creates a corresponding quote on the client’s server and links the two records using the external quote ID.
- **Custom Quote Line Item (QLI) table** — I maintain the table that displays all plans and packages for each quote directly in Salesforce, using data from the client’s server.
- **Lightning Web Components** — I built the screens for selecting accounts, markets, and plans, and added validation for effective dates and required inputs.
- **Apex and REST APIs** — I built JSON requests, handled API responses and errors, and mapped external account and quote IDs to Salesforce records.
- **Multi-market quotes** — I linked regional quotes to a parent quote and added rollback logic so a failed child record leaves no partial quote hierarchy in Salesforce.
- **Configuration** — I used Custom Metadata and Custom Settings so admins can adjust field mappings and filters without changing Apex code.

### Second-generation managed packages (2GP)

I managed the **full Salesforce packaging and release process**. I set up scratch orgs for development and testing, created the managed package, and used Salesforce CLI to build and track package versions. I resolved metadata dependency and Apex test coverage issues before promoting validated versions to **Released** status.

### Opportunity dashboard

I built a Lightning Web Components dashboard where users can search by opportunity name or stage, filter by amount and close date, and edit records inline. The dashboard loads opportunities once through Apex and handles filtering and pagination in the browser.

### Google Calendar integration

I used Apex and Named Credentials to connect Salesforce to Google Calendar. I worked on scheduling events through Queueable Apex and handling time zone differences so meetings appear at the intended local time.

## 🛠️ Tools I use

| Area | Technologies |
| --- | --- |
| Salesforce development | Apex, SOQL, triggers, Queueable Apex, Apex tests |
| User interfaces | Lightning Web Components (LWC), JavaScript, HTML, CSS, SLDS |
| Integrations | REST APIs, HTTP callouts, JSON, Named Credentials |
| Packaging and releases | Second-generation managed packages (2GP), scratch orgs, Salesforce CLI, Git, Azure DevOps |
| Other languages and tools | Java, Python, MySQL, Docker, VS Code, IntelliJ IDEA |

## 📂 Public repositories

- [Java Docker](https://github.com/Mohit12-coder/java-Docker) — A starter project for running a Java application in a Docker container.
- [Java Music Player](https://github.com/Mohit12-coder/Music-Player-using-JAVA-OOPs) — A console-based playlist manager that uses object-oriented Java to organize albums and tracks.

## 🌱 A little more about me

My academic background is in AI and Data Science at Teerthanker Mahaveer University. Outside work, I enjoy teaching math, physics, and computing, and spending time with my Labrador, Simba.

<details>
<summary>📈 GitHub stats</summary>

<p align="center">
  <img src="https://github-readme-stats.vercel.app/api?username=Mohit12-coder&amp;show_icons=true&amp;theme=tokyonight" alt="Mohit Yadav's GitHub stats" />
  <br />
  <img src="https://github-readme-streak-stats.herokuapp.com/?user=Mohit12-coder&amp;theme=tokyonight" alt="Mohit Yadav's GitHub contribution streak" />
</p>

</details>
