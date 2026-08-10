💱 Currency Converter

A simple, clean, and responsive Currency Converter built with HTML, CSS, and JavaScript.The project allows users to enter an amount, select two currencies, and get the latest exchange rate through an online exchange-rate API.

<img width="955" height="539" alt="image" src="https://github.com/user-attachments/assets/05feeac1-23a4-4502-b30c-d1be99c7b78a" />


✨ Features

💰 Enter any amount to convert

🌍 Supports a large list of currency codes

🔄 Select From and To currencies

🚩 Automatically updates currency flags

📡 Fetches exchange rates from the Frankfurter API

⚡ Calculates the converted amount instantly

🔁 Automatically loads the exchange rate when the page opens

🎨 Clean and modern user interface

📱 Simple and easy-to-use layout

🛠️ Technologies Used

HTML5 — Project structure and interface

CSS3 — Styling, layout, background, buttons, and responsive visual design

JavaScript (ES6+) — Application logic and API integration

Frankfurter API — Exchange-rate data

Flags API — Currency flag images

Font Awesome — Swap/arrow icon

📂 Project Structure

Currency-Converter/
│
├── index.html
├── style.css
├── app.js
├── code.js
├── background_image.png
└── README.md

⚙️ How It Works

The user enters an amount.

The currency dropdowns are populated using the currency list in code.js.

USD is selected as the default From currency.

PKR is selected as the default To currency.

When a currency is changed, its flag is updated automatically.

When the user clicks Get Exchange Rate, JavaScript sends a request to the Frankfurter API.

The API returns the current exchange rate.

The entered amount is multiplied by the exchange rate.

The converted result is displayed in the message area.

🔌 API

This project uses the Frankfurter API to retrieve exchange rates.

The JavaScript creates an API request using the selected source and target currencies.

Example:

https://api.frankfurter.dev/v2/rate/usd/pkr

Exchange rates are retrieved dynamically, so the displayed value can change over time.

🚩 Currency Flags

Currency flags are loaded dynamically using the Flags API.

When the user changes a currency, JavaScript finds its country code from code.js and updates the flag automatically.

🧠 JavaScript Logic

The main JavaScript functionality includes:

Creating currency options dynamically

Setting default currencies

Updating currency flags

Validating the entered amount

Fetching exchange-rate data

Calculating the final converted amount

Updating the result on the page

Loading the exchange rate automatically when the page starts

▶️ How to Run

Option 1 — Open Directly

Download or clone this repository.

Keep all project files in the same folder.

Open index.html in your browser.

Select currencies and enter an amount.

Click Get Exchange Rate.

Option 2 — VS Code

Open the project folder in Visual Studio Code.

Make sure index.html, style.css, app.js, and code.js are in the correct location.

Open index.html.

Run the project using a browser or the Live Server extension.

Use the currency converter.

📌 Important

Because the project uses an online API, an active internet connection is required to retrieve exchange-rate data.



📚 What I Learned

This project demonstrates practical use of:

DOM manipulation

JavaScript events

querySelector() and querySelectorAll()

Loops and objects

Functions

async/await

fetch()

JSON API responses

Input validation

Dynamic HTML elements

Template literals

CSS Flexbox

CSS gradients

Basic UI/UX design



👨‍💻 Author

Created as a JavaScript practice project to learn DOM manipulation, API integration, and frontend development.

⭐ If you like this project, consider giving the repository a Star on GitHub!
