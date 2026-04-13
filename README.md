# 🚀 My Blockchain Explorer Application

This project is a **custom-built Blockchain Explorer Web Application** developed using **Python and Flask**. It simulates core blockchain functionalities such as block creation, transaction handling, mining, and wallet balance tracking, all through an interactive web interface.

---

## 🔥 Key Features

* 🌐 **Interactive Web UI**
  Built using Flask and Bootstrap to visualize blockchain data in real-time.

* 🔗 **Blockchain Simulation**
  Implements block creation, hashing, and chain validation.

* 💰 **Wallet Balance Tracking**
  Dynamically calculates balances using both confirmed and pending transactions.

* ✅ **Transaction Validation (Enhanced)**

  * Prevents transactions with insufficient balance
  * Rejects invalid amounts (≤ 0)
  * Restricts large transactions (limit applied)

* ⛏ **Mining System (Improved)**

  * Increased mining reward
  * Includes transaction fees
  * Enhanced proof-of-work difficulty

* ⚡ **Real-Time Transaction Pool**
  Displays pending transactions before they are added to a block.

---

## 🛠️ Technologies Used

* Python
* Flask
* HTML, CSS (Bootstrap)
* REST APIs
* SHA-256 Hashing

---

## 📦 Installation & Setup

### 1. Install Python

Ensure Python 3.6+ is installed:
https://www.python.org/downloads/

---

### 2. Clone the Repository

```bash
git clone https://github.com/YOUR-USERNAME/YOUR-REPO-NAME.git
cd blockchain-project
```

---

### 3. Install Dependencies

```bash
pip install flask
```

---

### 4. Run the Application

```bash
python blockchain.py
```

---

### 5. Open in Browser

Go to:

```
http://localhost:5000
```

---

## 🧠 How It Works

1. Users create transactions between wallets
2. Transactions are stored in a pending pool
3. Mining validates transactions and adds them to a block
4. Each block is linked using cryptographic hashing
5. The chain grows securely with each mined block

---

## ✨ My Enhancements

Compared to the base project, I implemented:

* ✔ Transaction validation rules (amount, fee, limits)
* ✔ Increased mining reward system
* ✔ Improved proof-of-work difficulty
* ✔ Better error handling and messages
* ✔ Debug logs for block creation

---

## 📸 Features to Try

* Send a transaction
* Mine a block
* Check wallet balance
* View blockchain data

---

## 🚀 Future Improvements

* User authentication system
* Transaction history filtering
* Advanced UI improvements
* Deployment on cloud

---

## 👩‍💻 Author

**Umme Habeeba**

---

## 📌 Note

This project is for **educational purposes** and demonstrates the core concepts of blockchain in a simplified manner.
