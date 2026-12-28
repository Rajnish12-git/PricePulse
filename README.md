# 🛒 PricePulse – Smart Grocery Price Comparison

<p align="center">
  <strong>Compare prices. Buy smarter. Save more.</strong>
</p>

<p align="center">
  Compare grocery prices across Blinkit, Zepto, and Swiggy Instamart in one place.
</p>

<p align="center">
  <a href="https://pricepulse-1-0ai3.onrender.com/">Live Demo</a> •
  <a href="https://github.com/Rajnish12-git/PricePulse">GitHub Repository</a>
</p>

---

## 📌 The Story Behind PricePulse

The idea behind PricePulse came from a simple everyday experience.

As a bachelor living in a different city, away from home, ordering groceries online had become part of my daily routine.

Whenever I needed something, I often found myself opening Blinkit, searching for the same product on Zepto, and then checking Swiggy Instamart just to find out which platform offered the better price.

The same product could have different prices across these platforms.

Manually switching between applications and comparing products every time was repetitive and time-consuming.

That made me think:

**What if I could compare grocery prices across multiple platforms from a single place?**

That's how **PricePulse** started.

I built this platform to simplify grocery price comparison and help people make more informed purchasing decisions.

## 🚀 What is PricePulse?

PricePulse is a grocery price comparison platform that collects product listings from three popular quick-commerce platforms:

- Blinkit
- Zepto
- Swiggy Instamart

Users can search for a grocery product and compare its prices across platforms without manually visiting each application.

The platform also identifies matching products based on their package size and provides unit-price comparisons to make it easier to evaluate value for money.

## ✨ Key Features

### 🔍 Search Across Multiple Platforms
- Search for grocery products using a single search bar.
- Retrieve product listings from Blinkit, Zepto, and Instamart.
- View results together in one interface.

### 💰 Exact Product Price Comparison
- Identify matching products across platforms.
- Compare products with identical package sizes.
- Highlight the platform offering the lowest price.
- Display potential savings between platforms.

### 📊 Unit Price Analysis
- Compare products with different package sizes.
- Calculate standardized unit prices.
- Identify better value based on quantity rather than just the displayed price.

### 📦 Product Availability
- Display products found on individual platforms.
- Show products that do not have matching listings across multiple stores.

### ↕️ Sorting Options
Sort comparison results by:
- Lowest price
- Highest savings
- Product size / quantity

---

## 🛠️ Tech Stack

| Technology | Purpose |
|---|---|
| Python | Backend logic and data processing |
| FastAPI | REST API development |
| Selenium | Browser automation and product data extraction |
| Playwright | Browser automation support |
| Requests | HTTP requests and data retrieval |
| HTML5 | Frontend structure |
| CSS3 | Styling and responsive interface |
| JavaScript | Frontend interactions and API integration |
| Docker | Application containerization |
| Render | Application deployment |

## 🏗️ Project Structure

```text
PricePulse/
│
├── backend/
│   ├── app/
│   │   ├── api/
│   │   │   └── v1/
│   │   ├── schemas/
│   │   └── services/
│   │
│   ├── main.py
│   └── requirements.txt
│
├── frontend/
│   ├── index.html
│   ├── style.css
│   └── app.js
│
├── scraper/
│
├── Dockerfile
└── README.md
```

## ⚙️ How It Works

1. The user enters a grocery product name in the search bar.
2. The frontend sends the search request to the FastAPI backend.
3. The backend coordinates product data collection from the supported platforms.
4. Product information is processed and normalized.
5. Matching products are grouped based on product identity and package size.
6. Price comparison and unit-price calculations are performed.
7. The frontend displays the comparison results, savings, and product availability.

## 💻 Getting Started

### Prerequisites

Make sure you have the following installed:

- Python 3.10+
- pip
- Git
- Docker (optional)

### 1. Clone the Repository

```bash
git clone https://github.com/Rajnish12-git/PricePulse.git
```

### 2. Navigate to the Project

```bash
cd PricePulse
```

### 3. Create a Virtual Environment

```bash
python -m venv .venv
```

Activate it:

**Windows:**
```bash
.venv\Scripts\activate
```

**macOS / Linux:**
```bash
source .venv/bin/activate
```

### 4. Install Dependencies

```bash
pip install -r backend/requirements.txt
```

### 5. Start the Backend

**Windows PowerShell:**
```powershell
$env:PYTHONPATH="backend"
python -m uvicorn backend.main:app --reload
```

**macOS / Linux:**
```bash
PYTHONPATH=backend python -m uvicorn backend.main:app --reload
```

### 6. Open the Application

Visit:

```text
http://127.0.0.1:8000
```

The FastAPI backend also provides interactive API documentation at:

```text
http://127.0.0.1:8000/docs
```

---

## 🔌 API Endpoint

### Search Products

**Endpoint:**
```http
GET /api/v1/search?q={product_name}
```

**Example:**
```http
GET /api/v1/search?q=Amul%20Milk
```

This endpoint searches for the requested product and returns comparison data, including matching products, unit-price analysis, and available listings.

### Health Check

```http
GET /health
```

---

## 🐳 Docker Deployment

PricePulse includes a Dockerfile for containerizing the application.

Build the Docker image:

```bash
docker build -t pricepulse .
```

Run the container:

```bash
docker run -p 10000:10000 pricepulse
```

Open:

```text
http://localhost:10000
```

---

## 📚 What I Learned

Building PricePulse helped me explore several practical aspects of software development:

- Browser automation using Selenium and Playwright.
- Understanding HTTP requests and API communication.
- Exploring network requests used by e-commerce platforms.
- Extracting and processing product information.
- Matching products across different platforms.
- Implementing price comparison and unit-price calculations.
- Building REST APIs using FastAPI.
- Connecting frontend applications with backend services.
- Containerizing and deploying applications using Docker.

Most importantly, it taught me how to identify a real-world inconvenience and turn it into a practical software solution.

## ⚠️ Disclaimer

PricePulse is an independent learning and development project. It is not affiliated with, endorsed by, or officially connected to Blinkit, Zepto, or Swiggy Instamart.

Product availability, pricing, and search results may vary depending on location, platform updates, and other factors.

## 🔮 Future Improvements

- Improve product matching accuracy.
- Enhance data collection reliability.
- Add price history and price tracking.
- Introduce location-based comparisons.
- Improve comparison speed and overall user experience.

## 👨‍💻 Developer

**Rajnish Kumar**

- GitHub: [@Rajnish12-git](https://github.com/Rajnish12-git)
- Project Repository: [PricePulse](https://github.com/Rajnish12-git/PricePulse)
- Live Application: [Try PricePulse](https://pricepulse-1-0ai3.onrender.com/)

---

<p align="center">
  <strong>Built from a real-life problem, with the goal of making everyday shopping smarter. ❤️</strong>
</p>
