
# light-calculator
Lighting calculator for entrances and homes
# 💡 Калькулятор подъездного света | Stairwell Light Calculator

Открой Сайт/Open Site: https://qrz8.github.io/light-calculator/

[🇷🇺 Русский](#русский) | [🇬🇧 English](#english)
---
<a name="русский"></a>
## 🇷🇺 Русский

### О проекте
**Калькулятор подъездного света** — инструмент для расчета энергопотребления, затрат на электроэнергию и окупаемости модернизации освещения в подъездах многоквартирных домов (например, при переходе с ламп накаливания на светодиодные светильники с датчиками движения).

<img width="900" height="874" alt="2026-12-17_20-41-39" src="https://github.com/user-attachments/assets/d88e66de-cf87-4a0e-ab77-d275fb5aea32" />

### ✨ Основные возможности
* Расчет суточного, месячного и годового потребления электроэнергии (в кВт·ч).
* Подсчет финансовых затрат с учетом действующего тарифа.
* Сравнение разных типов ламп (накаливания, люминесцентные, светодиодные) и режимов работы (постоянный свет / датчики движения и звука).
* Оценка срока окупаемости при замене оборудования.

### 🚀 Быстрый старт

#### Клонирование репозитория
```bash
git clone https://github.com
cd stairwell-light-calculator
```

#### Запуск
*(Укажите здесь актуальную команду для вашего стека, например:)*
* **Веб-версия:** откройте `index.html` в браузере.
* **Python:** `python main.py`
* **Node.js:** `npm install && npm start`

### 📊 Пример расчета

| Параметр | Старое освещение | Новое освещение |
| :--- | :--- | :--- |
| **Тип лампы** | Лампа накаливания (60 Вт) | LED с датчиком (10 Вт) |
| **Количество точек** | 10 шт. | 10 шт. |
| **Время работы в сутки** | 24 часа | 2 часа (суммарно) |
| **Потребление в год** | 5 256 кВт·ч | 73 кВт·ч |

### 🛠 Технологии
* *(Укажите ваш стек: HTML/CSS/JS, Python, React и т.д.)*

### 📄 Лицензия
Этот проект распространяется под лицензией MIT. Подробнее см. в файле `LICENSE`.

---

<a name="english"></a>
## 🇬🇧 English

### About the Project
**Stairwell Light Calculator** is a tool designed to calculate energy consumption, electricity costs, and the payback period for upgrading lighting in apartment building stairwells (e.g., switching from incandescent bulbs to LED fixtures with motion sensors).

<img width="912" height="865" alt="2026-12-17_21-41-13" src="https://github.com/user-attachments/assets/decb7fc1-d389-4d4a-8a2c-9f70124433eb" />

### ✨ Key Features
* Calculation of daily, monthly, and annual electricity consumption (in kWh).
* Cost estimation based on current electricity tariffs.
* Comparison of different bulb types (incandescent, fluorescent, LED) and operating modes (continuous lighting vs. motion/sound sensors).
* Payback period estimation for equipment replacement.

### 🚀 Quick Start

#### Clone the repository
```bash
git clone https://github.com
cd stairwell-light-calculator
```

#### Run
*(Specify the command for your tech stack, for example:)*
* **Web version:** open `index.html` in your browser.
* **Python:** `python main.py`
* **Node.js:** `npm install && npm start`

### 📊 Calculation Example

| Parameter | Old Lighting | New Lighting |
| :--- | :--- | :--- |
| **Bulb Type** | Incandescent (60W) | LED with sensor (10W) |
| **Number of Fixtures** | 10 pcs | 10 pcs |
| **Operating Time / Day** | 24 hours | 2 hours (total) |
| **Annual Consumption** | 5,256 kWh | 73 kWh |

### 🛠 Tech Stack
* *(List your stack here: HTML/CSS/JS, Python, React, etc.)*

Hallway Lighting Cost Calculator

A lightweight tool to estimate daily, monthly, and annual electricity costs for hallway lighting based on bulb wattage, usage hours, and local energy rates.

Features

• Energy Consumption: Calculates total kilowatt-hours (kWh) used over custom time periods.
• Cost Estimation: Estimates electricity expenses using your local price per kWh.
• Bulb Comparison: Helps compare running costs between LED, CFL, and incandescent bulbs.

Formula

The calculation uses the standard energy cost formula:
Cost = (Watts × Hours ÷ 1,000) × Rate per kWh

Usage

1. Clone or download the repository.
2. Run the program in your terminal:bash
python calculator.py
Используйте код с осторожностью.
3. Enter the requested inputs when prompted:
	• Number of bulbs
	• Wattage per bulb (W)
	• Average daily usage (hours)
	• Electricity rate ($/kWh)

Example Output

text
Number of bulbs: 2
Wattage per bulb: 9W
Daily usage: 6 hours
Electricity rate: $0.15/kWh

Daily Cost:   $0.02
Monthly Cost: $0.49
Yearly Cost:  $5.91
Используйте код с осторожностью.

### 📄 License
This project is licensed under the MIT License. See the `LICENSE` file for details.
