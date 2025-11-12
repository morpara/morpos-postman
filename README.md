# 🪙 Morpara API Collection

This repository contains the **Morpara** Payment System Postman API Collection.  
It provides ready-to-use API requests for payment operations, merchant management, reporting, and integration testing.

---

## 🚀 Overview

The **Morpara API Collection** helps developers quickly integrate with the Morpara payment infrastructure.  
It includes endpoints for all major operations such as payment processing, merchant onboarding, and reporting.

---

## 📁 Contents

File: `Morpara API Collection.postman_collection.json`

This collection includes the following sections:

- 🧾 **Auth**: Authentication using API keys  
- 💳 **Payment**: Initiate, query, cancel, and refund payments  
- 🏦 **Merchant**: Create, update, and list merchant accounts  
- 📊 **Reports**: Fetch transaction and reconciliation reports  
- ⚙️ **Utilities**: Test and system status endpoints  

---

## 🧠 Requirements

You’ll need the following tools to use this collection:

- [Postman](https://www.postman.com/downloads/) or [Insomnia](https://insomnia.rest/download)
- Morpara API credentials (API Key / Secret)

---

## 🔧 Setup

1. Clone or download this repository:
   ```bash
   git clone https://github.com/<username>/morpara-api-collection.git
   ```
2. Open Postman.
3. Click **Import**.
4. Select the `Morpara API Collection.postman_collection.json` file.
5. Configure the following environment variables:
   - `base_url`
   - `api_key`
   - `secret`
   - `merchant_id` (optional)

---

## 🧩 Environment Example

```json
{
  "base_url": "https://api.morpara.com",
  "api_key": "YOUR_API_KEY",
  "secret": "YOUR_SECRET_KEY",
  "merchant_id": "123456789"
}
```

---

## ▶️ Usage

1. Select the appropriate environment.
2. Run the authentication request first.
3. Test payment or query requests.
4. Review the responses directly in Postman.

---

## 🧾 License

This collection is shared for **integration and testing purposes only**.  
All rights reserved by **Morpara**.
