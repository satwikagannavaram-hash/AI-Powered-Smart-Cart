# 🛒 Smart Cart –  Multi-Platform Product Price Comparator

Smart Cart is a Flask-based web application that enables users to compare grocery and household product prices across multiple quick-commerce platforms such as **Blinkit**, **Zepto**, and **Instamart**. The platform helps users identify the best available deals, reducing both shopping costs and the time spent switching between multiple applications.

Designed with a clean and responsive interface, Smart Cart combines automated price aggregation, intelligent fallback mechanisms, and direct shopping links to provide a seamless price comparison experience.

---

## ✨ Features

### 🔍 Multi-Platform Product Search
Search for a product once and compare its prices across Blinkit, Zepto, and Instamart from a single interface.

### 💰 Intelligent Price Comparison
Displays the lowest available price along with prices from all supported platforms, allowing users to make informed purchasing decisions.

### ⚡ Real-Time Price Aggregation
Fetches product prices from supported platforms whenever available to ensure up-to-date comparisons.

### 🛡️ Smart Fallback Mechanism
In cases where live data cannot be retrieved, the application provides estimated prices to ensure uninterrupted functionality.

### 🔗 Deep Linking
Allows users to directly open the selected product in the corresponding shopping application or website for quick checkout.

### 📱 Responsive User Interface
Built with HTML, CSS, and JavaScript to provide a clean, intuitive, and mobile-friendly user experience.

---

## 🛠️ Tech Stack

### Backend
- Python
- Flask

### Frontend
- HTML5
- CSS3
- JavaScript

### Data Processing
- Requests
- BeautifulSoup (Web Scraping)

### Other Tools
- Git
- GitHub

---

## 📂 Project Structure

```text
Smart-Cart/
│
├── app/
│   ├── routes.py
│   ├── services/
│   ├── templates/
│   └── static/
│
├── requirements.txt
├── run.py
├── README.md
└── LICENSE
```

---

## 🚀 Installation

### 1. Clone the Repository

```bash
git clone https://github.com/satwikagannavaram-hash/Smart-Cart.git
```

### 2. Navigate to the Project Directory

```bash
cd Smart-Cart
```

### 3. Create a Virtual Environment (Recommended)

**Windows**

```bash
python -m venv venv
venv\Scripts\activate
```

**Linux/macOS**

```bash
python3 -m venv venv
source venv/bin/activate
```

### 4. Install Dependencies

```bash
pip install -r requirements.txt
```

---

## ▶️ Running the Application

Start the Flask server using:

```bash
python run.py
```

Open your browser and visit:

```
http://localhost:5000
```

---

## 💡 How It Works

1. User enters a product name.
2. The application searches across supported platforms.
3. Prices are collected and compared.
4. If live prices are unavailable, estimated prices are displayed.
5. Products are ranked based on price.
6. Users can directly open the preferred platform to purchase the product.

---

## 🎯 Key Highlights

- Compare products across multiple quick-commerce platforms
- Intelligent fallback pricing system
- Real-time product search
- Clean and responsive interface
- Direct shopping links
- Easy to deploy and extend

---

## 🔮 Future Enhancements

- User authentication and personalized shopping lists
- Price history and trend visualization
- Product availability tracking
- AI-based deal recommendations
- Wishlist and price-drop notifications
- Support for Amazon, Flipkart, BigBasket, and JioMart
- Barcode scanning for instant product search
- Voice-enabled product search

---

## 🤝 Contributing

Contributions are welcome!

1. Fork the repository.
2. Create a feature branch.

```bash
git checkout -b feature-name
```

3. Commit your changes.

```bash
git commit -m "Add new feature"
```

4. Push to your branch.

```bash
git push origin feature-name
```

5. Open a Pull Request.

---

## 📄 License

This project is licensed under the MIT License.

---
