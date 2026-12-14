<div align="center">

<img src="https://capsule-render.vercel.app/api?type=wave&color=0:0f172a,50:2563eb,100:06b6d4&height=190&section=header&text=PricePilot&fontSize=52&fontColor=ffffff&fontAlignY=40&desc=Automate%20the%20hunt.%20Compare%20with%20clarity.&descAlignY=65&descSize=15" width="100%" />

### 🛒 Product research, minus the repetitive browsing.

PricePilot is a Python web-automation project that searches Amazon product listings, extracts useful product details, filters sponsored results, and exports the collected data into a formatted Excel workbook.

<img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white" />
<img src="https://img.shields.io/badge/Selenium-43B02A?style=for-the-badge&logo=selenium&logoColor=white" />
<img src="https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white" />
<img src="https://img.shields.io/badge/Excel-217346?style=for-the-badge&logo=microsoftexcel&logoColor=white" />

[🚀 View source](https://github.com/fw-codes/PricePilot) · [🐛 Issues](https://github.com/fw-codes/PricePilot/issues)

</div>

---

## 👀 Preview

<p align="center">
<img src="https://github.com/user-attachments/assets/ed141c36-4cd5-450a-9ddb-01ceb21ee34d" alt="PricePilot animated project preview" width="100%" />
</p>

## ✨ Features

- 🔎 Search Amazon listings for a product entered by the user.
- 🤖 Automate browser navigation and listing extraction with Selenium.
- 🧾 Collect product names, prices, ratings, and product links.
- 🚫 Filter out sponsored listings.
- 📊 Export results to an Excel workbook.
- 🔗 Keep product links clickable in the spreadsheet.
- 🎨 Apply spreadsheet formatting for easier scanning.

## 🔄 How it works

1. Launches Chrome through Selenium.
2. Opens Amazon and searches for the requested product.
3. Scrolls through listings to load product results.
4. Extracts product information and filters sponsored entries.
5. Writes the collected data into an Excel file.

## 🧰 Tech stack

| Tool | Role |
| --- | --- |
| Python | Core scripting and automation |
| Selenium | Browser control and page interaction |
| Pandas | Data handling |
| OpenPyXL | Excel workbook creation and formatting |

## ⚙️ Getting started

### Prerequisites
- Python installed on your system
- Google Chrome installed
- ChromeDriver compatible with your installed Chrome version

### 1. Clone the repository

~~~bash
git clone https://github.com/fw-codes/PricePilot.git
cd PricePilot
~~~

### 2. Install dependencies

~~~bash
pip install -r requirements.txt
~~~

### 3. Configure ChromeDriver

Place the compatible ChromeDriver where the project expects it. If needed, update the driver path in the source code. For example:

~~~python
service = Service("chromedriver.exe")
~~~

### 4. Run PricePilot

~~~bash
python main.py
~~~

### 5. Search for a product

Enter a product name when prompted, for example:

~~~text
Enter product name: Asus Laptops i5 13th gen
~~~

The script generates `products_prices.xlsx` with the extracted product details and clickable product links.

## 📁 Output

| Column | Description |
| --- | --- |
| Product Name | Listing title |
| Price | Displayed product price |
| Rating | Displayed product rating, when available |
| Product Link | Link to the product listing |

## ⚠️ Notes

- This project currently targets Amazon; it is not yet a multi-store price tracker.
- Website layouts and automation behavior can change, so selectors may need maintenance.
- Use responsibly and respect the target website’s terms and access rules.

## 🌱 Future ideas

- Support additional e-commerce websites.
- Track prices over time.
- Compare products across stores.
- Add configurable filters and export options.

## 👩‍💻 Author

**Faariah Waseem** · [GitHub](https://github.com/fw-codes) · [LinkedIn](https://www.linkedin.com/in/faariah-waseem)

<div align="center">
*Built to make product research a little less repetitive.* 💙
</div>
