# playwright-automation-framework
playwright-automation-framework/
│── tests/
│   ├── login.spec.js
│   ├── api.spec.js
│
│── pages/📁 tests/api.spec.js
│   ├── LoginPage.js
│
│── utils/
│   ├── testData.js
│
│── playwright.config.js
│── package.json
│── README.md
│── .gitignore

📁 tests/api.spec.js
const { test, expect } = require('@playwright/test');

test('GET Users API', async ({ request }) => {
  const response = await request.get('https://reqres.in/api/users');

  expect(response.status()).toBe(200);

  const body = await response.json();
  expect(body.data.length).toBeGreaterThan(0);
});

📁 utils/testData.js
module.exports = {
  user: {
    username: 'admin',
    password: 'admin123'
  }
};

📁 .gitignore
node_modules
playwright-report
test-results
.env
# Playwright Automation Framework (UI + API)

## 🚀 Tech Stack
- Playwright (JavaScript)
- API Testing
- Page Object Model

## 📂 Features
- UI Automation using Playwright
- API Testing using Playwright request
- Reusable Page Objects
- HTML Reporting

## ▶️ How to Run

```bash
npm install
npx playwright install
npm test

📊 Reports
npx playwright show-report

#Push to GitHub

```bash
git init
git add .
git commit -m "Playwright UI + API framework"
git branch -M main
git remote add origin <your-repo-link>
git push -u origin main
