# 📦 Smart Warehouse Picker

An intelligent, zone-aware warehouse order picking and route optimization system designed to minimize picker travel distance while respecting temperature-sensitive storage constraints.

---

## 🚀 Overview

In modern cold-chain and multi-zone warehouses, picking items in a random order leads to wasted travel time and product spoilage. **Smart Warehouse Picker** solves this by modeling the warehouse floor as a weighted graph and computing the optimal picking sequence across distinct temperature zones:

1. **Ambient** (Dry / Room Temperature)
2. **Cold Room** (Chilled / Refrigerated)
3. **Freezer** (Frozen Goods)
4. **Deep Freeze** (Ultra-Low Temperature)

By prioritizing route efficiency alongside thermal constraints, the system ensures temperature-sensitive items are picked in the right sequence without unnecessary backtracking.

---

## ✨ Key Features

- **Graph-Based Route Optimization:** Uses graph algorithms (`NetworkX`) to calculate the shortest and most efficient picking path across warehouse aisles and racks.
- **Multi-Zone Sequencing:** Automatically groups and orders picks based on temperature zones (`Ambient` $\rightarrow$ `Cold Room` $\rightarrow$ `Freezer` $\rightarrow$ `Deep Freeze`) to prevent thermal degradation.
- **Validated Data Models:** Strict schema validation for inventory items, warehouse coordinates, and pick lists using `Pydantic`.
- **Interactive Picker Dashboard:** Clean, responsive `React` frontend allowing warehouse operators to generate pick lists, visualize routes, and track picking progress.

---

## 🛠️ Tech Stack

### **Backend & Optimization Engine**
- **Python 3.x**
- **NetworkX** – Warehouse grid graph modeling & shortest-path computation
- **NumPy** – Distance matrix calculations & numerical operations
- **Pydantic** – Data validation and structured API payloads

### **Frontend**
- **React** (Vite)
- **JavaScript (ES6+) / HTML5 / CSS3**

---

## 📂 Project Structure

```text
smart-warehouse-picker/
├── backend/               # Python route optimization logic & API
│   └── ...
├── frontend/              # React + Vite web interface
│   ├── src/
│   └── package.json
└── README.md              # Project documentation
```

---

## ⚙️ Local Setup & Installation

### 1. Clone the Repository
```bash
git clone https://github.com/prathmeshthakur009/smart-warehouse-picker.git
cd smart-warehouse-picker
```

### 2. Backend Setup
```bash
cd backend
python -m venv venv

# Activate virtual environment
# On Windows:
venv\Scripts\activate
# On macOS/Linux:
source venv/bin/activate

pip install -r requirements.txt
# Run the backend server (update entry file name if different, e.g., main.py / app.py)
python main.py
```

### 3. Frontend Setup
```bash
cd frontend
npm install
npm run dev
```

---

## 🎯 Future Enhancements

- Real-time batch picking for multiple simultaneous orders
- Barcode / QR scan verification simulation for picked items
- Live analytics dashboard for distance saved vs. unoptimized picking

---

## 👤 Author

**Prathmesh Thakur**  
- GitHub: [@prathmeshthakur009](https://github.com/prathmeshthakur009)
