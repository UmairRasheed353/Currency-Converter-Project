# 💱 Currency Converter

> A simple, clean, and responsive **Currency Converter** built with **HTML, CSS, and JavaScript**.

The project allows users to enter an amount, select two currencies, and get the latest exchange rate through an online exchange-rate API.

---
<img width="955" height="539" alt="image" src="https://github.com/user-attachments/assets/c28ea97d-3186-4bfa-8b44-848635344616" />


## ✨ Features

* 💰 Enter any amount to convert
* 🌍 Supports a large list of currency codes
* 🔄 Select **From** and **To** currencies
* 🚩 Automatically updates currency flags
* 📡 Fetches exchange rates from the **Frankfurter API**
* ⚡ Calculates the converted amount instantly
* 🔁 Automatically loads the exchange rate when the page opens
* 🎨 Clean and modern user interface
* 📱 Simple and easy-to-use layout

---

## 🛠️ Technologies Used

| Technology             | Purpose                                  |
| ---------------------- | ---------------------------------------- |
| 🌐 **HTML5**           | Project structure and interface          |
| 🎨 **CSS3**            | Styling, layout, background, and buttons |
| ⚡ **JavaScript**       | Application logic and API integration    |
| 📡 **Frankfurter API** | Exchange-rate data                       |
| 🚩 **Flags API**       | Currency flag images                     |
| ⭐ **Font Awesome**     | Swap/arrow icon                          |

---

## 📂 Project Structure

```text
Currency-Converter/
│
├── 📄 index.html
├── 🎨 style.css
├── ⚡ app.js
├── 📋 code.js
├── 🖼️ background_image.png
└── 📖 README.md
```

---

## ⚙️ How It Works

### 1️⃣ Enter Amount

The user enters the amount they want to convert.

### 2️⃣ Select Currencies

The user selects:

* **From Currency**
* **To Currency**

USD is selected as the default **From** currency and PKR as the default **To** currency.

### 3️⃣ Currency Flags

When the selected currency changes, its corresponding flag is automatically updated.

### 4️⃣ Get Exchange Rate

When the user clicks **Get Exchange Rate**, JavaScript sends a request to the **Frankfurter API**.

### 5️⃣ Calculate Result

The API returns the exchange rate, and JavaScript calculates the final converted amount.

### 6️⃣ Display Result

The converted amount is displayed on the screen.

---

## 🔌 API Integration

This project uses the **Frankfurter API** to retrieve exchange rates.

### API Example

```text
https://api.frankfurter.dev/v2/rate/usd/pkr
```

The exchange rate is retrieved dynamically, so the displayed value can change over time.

---

## 🚩 Currency Flags

Currency flags are loaded dynamically using the **Flags API**.

When the user changes a currency:

```text
Currency Code
      ↓
Country Code
      ↓
Flags API
      ↓
Updated Flag
```

JavaScript finds the corresponding country code from `code.js` and updates the flag automatically.

---

## 🧠 JavaScript Functionality

The JavaScript code handles:

* 🔹 Creating currency options dynamically
* 🔹 Setting default currencies
* 🔹 Updating currency flags
* 🔹 Validating the entered amount
* 🔹 Fetching exchange-rate data
* 🔹 Calculating the final converted amount
* 🔹 Updating the result on the page
* 🔹 Loading the exchange rate automatically

---

## ▶️ How to Run

### 💻 Option 1 — Open Directly

1. Download or clone this repository.
2. Keep all project files in the same folder.
3. Open `index.html` in your browser.
4. Enter an amount.
5. Select the currencies.
6. Click **Get Exchange Rate**.

---

### 🧑‍💻 Option 2 — Run in VS Code

1. Open the project folder in **Visual Studio Code**.
2. Make sure these files are present:

```text
index.html
style.css
app.js
code.js
```

3. Open `index.html`.
4. Run the project using your browser or **Live Server**.
5. Start converting currencies.

---

## 📌 Important

> 🌐 An active internet connection is required because the project uses an online API to retrieve exchange-rate data.

---

## 📚 What I Learned

Through this project, I practiced:

* 🧩 DOM Manipulation
* 🖱️ JavaScript Events
* 🔎 `querySelector()`
* 🔎 `querySelectorAll()`
* 🔄 Loops and Objects
* 🧮 Functions
* ⏳ `async/await`
* 🌐 `fetch()`
* 📦 JSON API Responses
* ✅ Input Validation
* ⚡ Dynamic HTML Elements
* 📝 Template Literals
* 📐 CSS Flexbox
* 🎨 CSS Gradients
* 🖥️ Basic UI/UX Design

---




## 👨‍💻 Author

Created as a **JavaScript practice project** to learn:

> **DOM Manipulation • API Integration • JavaScript • Frontend Development**

---

## ⭐ Support

If you like this project, consider giving the repository a **⭐ Star** on GitHub!

---

<div align="center">

### 💱 Currency Converter

**Built with ❤️ using HTML, CSS & JavaScript**

⭐ **Star this repository if you found it useful!**

</div>
