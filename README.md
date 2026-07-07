[Autoscout24 Product Script](https://apify.com/hello.datawizards/autoscout24-product-script?fpr=data)

---

# 🚗 Autoscout24 Product Script · Apify Actor

Extract **clean, structured vehicle listing data** from Autoscout24 with precision.
Perfect for automotive analytics, price research, marketplace monitoring, dealership automation, and more.

Built and maintained by **[DataWizards](https://linkedin.com/in/data-wizards-aa8080342)**.

---

## 📌 What Is `Autoscout24 Product Script`?

The **Autoscout24 Product Script** Apify Actor is designed to **scrape detailed vehicle information** from Autoscout24 listing pages—fully automated, fast, and reliable.

It extracts rich vehicle data such as:

- Car name, model & brand
- Price & currency
- Registration date
- Mileage & fuel type
- Power specifications
- Vehicle condition
- Seller information
- Location & Google Maps link
- All listing images

This actor is ideal for developers, auto dealers, data analysts, resellers, price-comparison platforms, and automotive research teams.

---

## 🧠 Key Features

### ✔️ High-quality, structured JSON output

Get consistent data ready for analytics or automation workflows.

### ✔️ Full vehicle detail extraction

Including **brand, model, fuel type, mileage, power, condition, seller type, images, and more**.

### ✔️ Supports Autoscout24 EU-wide

Works across all Autoscout24 country domains.

### ✔️ Proxy Support (RESIDENTIAL included)

Ensures reduced blocking and smooth scraping at scale.

### ✔️ Lightweight & Fast

Optimized to fetch vehicle details without unnecessary overhead.

---

## 🛠️ Input Schema

This actor only requires **proxy configuration** to operate.
Example input:

```
{
  "proxyConfiguration": {
    "useApifyProxy": true,
    "apifyProxyGroups": [
      "RESIDENTIAL"
    ]
  }
}
```

### 🔐 Proxy Configuration Details

- **useApifyProxy** — Must be `true`.
- **apifyProxyGroups** — `"RESIDENTIAL"` recommended for optimal stability and fewer blocks.

---

## 📤 Output Example

Below is a real output sample from this actor:

```
[
  {
    "Name:": "Zastava Yugo",
    "Price Currency:": "EUR",
    "Price:": 1800,
    "Availability:": "InStock",
    "Brand:": "Zastava",
    "Model:": "Yugo",
    "Vehicle Condition:": "UsedCondition",
    "Body Type:": "Other",
    "First registration:": "1991-03-01",
    "Mileage:": 40000,
    "Unit:": "KMT",
    "Fuel Type:": "Gasoline",
    "Power:": "55 kW (75 hp)",
    "Paint:": "Others",
    "Seller:": "Private seller",
    "Contact:": null,
    "Location:": "La Force",
    "Location Google Maps:": "https://www.google.com/maps?q=11270+La+Force%2C+FR",
    "Image URL:": [
      "https://prod.pictures.autoscout24.net/listing-images/b64cfb0e-187c-436d-8f45-5b17c30d35cb_ca9f84ef-56cd-405e-9939-59045f81ba5c.jpg/120x90.jpg",
      "https://prod.pictures.autoscout24.net/listing-images/b64cfb0e-187c-436d-8f45-5b17c30d35cb_bdb98f41-7efe-4c28-833a-83524c4ae042.jpg/120x90.jpg"
    ]
  }
]
```

---

## 🚀 Use Cases

### 📈 Automotive Market Intelligence

Track pricing trends, compare models, and perform cross-country analytics.

### 🏪 Dealership Automation

Feed data into CRM, stock systems, valuation tools, or websites.

### 🤖 SaaS & Tool Builders

Power your automotive AI, comparison platforms, or dashboards.

### 🔍 Competitor Monitoring

Monitor vehicle stock, pricing changes, and availability across markets.

### 📊 Data Aggregation

Create large datasets for ML, forecasting, or pricing algorithms.

---

## ✅ Best Practices

✔ Always use **RESIDENTIAL proxies** for large datasets
✔ Use delays or scheduling for high-volume scraping
✔ Validate URLs before queueing them
✔ Use Apify Storage to manage large result sets
✔ Combine with Apify Dataset Export for CSV/JSON/Excel feeds

---

## 📦 Additional Features (Why This Actor Stands Out)

- 🚀 Highly optimized for Autoscout24 structure
- 🧩 Flexible enough to integrate with any backend or data pipeline
- 🛡️ Designed to avoid common rate-limits and blocks
- 🔍 Includes seller & location extraction
- 🖼️ Downloads **ALL** listing thumbnails for further analysis

---

## 🤝 Support

If you want **new fields**, **custom data formats**, **integration help**, or **bulk scraping features**,
**DataWizards are always ready for you!**

📩 **Email:** [hello.datawizard@gmail.com](mailto:hello.datawizard@gmail.com)
✉️ **Subject:** `Autoscout24 Product Script – Custom Support`
🔗 **Connect:** [https://linkedin.com/in/data-wizards-aa8080342](https://linkedin.com/in/data-wizards-aa8080342)

---

## 🧰 Need Custom or Simplified Outputs?

We can tailor:

- Custom JSON structure
- CSV, Excel, or API-ready output
- Localized filters (price, brand, fuel type, registration year, etc.)
- Bulk Autoscout24 country-wide crawlers
- Advanced automation & monitoring solutions

Just reach out — we build scalable and powerful data extraction tools.

---

## 🐞 Feedback & Bug Reports

If you spot a bug or want us to add new functionality:

📧 Email: **[hello.datawizard@gmail.com](mailto:hello.datawizard@gmail.com)**
🛠️ **Subject:** `Bug Report – Autoscout24 Product Script`

DataWizards will get back to you quickly.

---

## 🔍 SEO Keywords (Optional but recommended)

`Autoscout24 scraper`, `car listing extractor`, `vehicle data scraper`,
`Autoscout24 product API`, `Apify Autoscout24`, `car market data tool`,
`automotive analytics`, `structured JSON vehicle data`, `AutoScout scraper`.

---

### 🏁 Start extracting Autoscout24 vehicle listings smarter, faster, and in clean structured JSON — powered by DataWizards.