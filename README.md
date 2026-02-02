Here is a professional **README** file for your script. You can save this as a text file or paste it into the "Description" box if you publish this script on TradingView.

---

# Ultimate V3 - Multi-Strategy Confluence Indicator

## 📈 Overview

**Ultimate V3** is a powerhouse trading script that unifies four distinct, high-performance algorithms into a single trading system. Instead of relying on one indicator, this script uses a **"Majority Vote"** logic to filter out noise and false signals.

It combines **Trend Following**, **Momentum**, **Volume Analysis**, and **Smart Money Concepts** to generate high-probability Entry and Exit signals.

## 🧠 The 4 Core Algorithms

### 1. Pivot Trend (Trend)

* **Role:** Identifies the overall market direction using ATR-based Pivot Highs/Lows.
* **Visual:** The **Blue/Red Stepped Line**.
* **Logic:** If price is above the line, the macro trend is Bullish. If below, Bearish.

### 2. ZLEMA w/ Kalman Filter (Momentum)

* **Role:** Detects immediate short-term momentum shifts with zero lag.
* **Visual:** **Orange** (Fast) and **Aqua** (Medium) wavy lines.
* **Logic:** Uses a Kalman Filter to reduce noise. Crossovers provide early warnings before the main trend changes.

### 3. Predicta Futures V4 (Confluence)

* **Role:** A complex scoring engine that analyzes RSI, MACD, Volume Delta, and Supertrend.
* **Visual:** **Top Right Table**.
* **Logic:** Calculates a "Confluence Score" (e.g., 4/5). High scores confirm the strength of a move.

### 4. Smart Money Structure (Structure)

* **Role:** Identifies Institutional Activity, Break of Structure (BOS), and Change of Character (CHoCH).
* **Visual:** **"Buy"/"Sell" Labels** and the **Bottom Right Table**.
* **Logic:** Spots when the market structure breaks (e.g., making a Higher High after a downtrend).

---

## 💎 The Master Signal (How to Trade)

The script calculates a vote from all 4 algorithms. A **Master Signal** is generated **ONLY** if **3 out of 4** algorithms agree.

### 🟢 STRONG BUY (Entry Long)

* **Symbol:** 💎 **Green Diamond** + text "**STRONG BUY**"
* **Condition:** At least 3 indicators are Bullish.
* **Confirmation:** Ideally, the **Pivot Trend Line** is Blue.

### 🔴 STRONG SELL (Entry Short)

* **Symbol:** 💎 **Pink Diamond** + text "**STRONG SELL**"
* **Condition:** At least 3 indicators are Bearish.
* **Confirmation:** Ideally, the **Pivot Trend Line** is Red.

---

## 🗺️ Visual Legend & Cheat Sheet

| Feature | Symbol/Color | Meaning | Action |
| --- | --- | --- | --- |
| **Master Buy** | 💎 (Green) | **Strong Consensus Buy** | **ENTER LONG** |
| **Master Sell** | 💎 (Pink) | **Strong Consensus Sell** | **ENTER SHORT** |
| **Early Buy** | ▲ (Gold) | **ZLEMA Crossover** | Get Ready / Scalp Long |
| **Early Sell** | ▼ (Aqua) | **ZLEMA Crossunder** | Get Ready / Scalp Short |
| **Structure Buy** | "Buy" (Green) | **Smart Money Break** | Trend Reversal Likely |
| **Structure Sell** | "Sell" (Red) | **Smart Money Break** | Trend Reversal Likely |
| **Pivot Line** | Blue Line | **Bullish Trend** | Look for Buys |
| **Pivot Line** | Red Line | **Bearish Trend** | Look for Sells |

---

## ⚙️ Installation Guide

1. Open **TradingView**.
2. Click usually on **Pine Editor** at the bottom of the screen.
3. Click **Open** -> **New Blank Indicator**.
4. Delete all existing code.
5. Paste the **Ultimate V3** code.
6. Click **"Add to Chart"**.
7. **Save** the script as "Ultimate V3".

---

## 🛠️ Configuration & Settings

You can customize the sensitivity in the indicator settings:

* **1. Pivot Trend:** Adjust `Left Bars` / `Right Bars` to make the trend line faster (lower numbers) or smoother (higher numbers).
* **2. ZLEMA:** Toggle `Kalman Filter` ON/OFF. OFF is faster but has more noise; ON is smoother.
* **3. Predicta:** Adjust `Min Confluence`. Default is 5. Lower it to 3 or 4 to get more signals (but more risk).
* **💎 ULTIMATE MASTER:** You can toggle the Master Diamonds ON/OFF here.

---

## ⚠️ Disclaimer

*This script is for educational and analytical purposes only. No indicator is 100% accurate. Always use proper risk management (Stop Losses) and never risk money you cannot afford to lose.*
