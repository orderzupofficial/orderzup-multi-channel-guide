# orderzup-multi-channel-guide
Guide and examples for connecting multi-channel orders (Shopify, Amazon, Flipkart, WooCommerce) to OrderzUp.
# 📦 How to Connect Multi-Channel Orders to OrderzUp  

OrderzUp helps D2C brands centralize orders from Shopify, Amazon, Flipkart, WooCommerce, and other sales channels.  
This guide shows how to set up integrations, test them, and go live.  

---

## 🔑 Step 1: Get Your API Credentials  
1. Log in to your **OrderzUp Dashboard**.  
2. Go to **Settings → API Keys**.  
3. Copy your **API Key** and **Secret Key**.  

---

## 🛒 Step 2: Connect Your Sales Channels  

### Shopify  
- Install the **OrderzUp App** from the Shopify App Store.  
- Enter your OrderzUp API credentials.  
- Enable order + inventory sync.  

### Amazon / Flipkart  
- Go to **OrderzUp Integrations**.  
- Authorize your seller account.  
- Map SKUs with your inventory.  

### WooCommerce (Example via REST API)  
```python
import requests

url = "https://api.orderzup.com/orders/import"
headers = {"Authorization": "Bearer YOUR_API_KEY"}
data = {
  "channel": "woocommerce",
  "order_id": "12345",
  "items": [
    {"sku": "SKU001", "qty": 2},
    {"sku": "SKU002", "qty": 1}
  ]
}

response = requests.post(url, json=data, headers=headers)
print(response.json())

---

👉 Just create a repo on GitHub, add a file called **`README.md`**, paste the above content, and commit. Done 🎉  

Would you also like me to give you **one example script file** (like `woocommerce_import.py`) so you can add a `/examples` folder in the repo? That will make it look more professional.

