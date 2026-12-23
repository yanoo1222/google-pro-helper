# Google Pro Helper

This repository contains two independent versions: the browser extension version and the batch version. Each retains its own directory structure and original code.

| Version | Directory | Description |
| --- | --- | --- |
| Browser Extension Version | [extension](./extension/) | Browser extension project, including the extension manifest, popup page, scripts, and icons. |
| Batch Version | [batch](./batch/) | Local console project for batch account task management, including the web interface, backend, startup scripts, and tests. |

## Directory Structure

```text
google-pro-helper/
├── extension/   # Browser extension version
├── batch/       # Batch version
├── .gitignore
└── README.md
```

## Browser Extension Version

The original Linuxdo post is here:

[https://linux.do/t/topic/3123997](https://linux.do/t/topic/3123997)

(💰 Free activation of Google AI Pro 12 / 24 months | offer token injection)

(Most of my accounts were made in bulk using a registration bot; the principle is the same. I got seven in total and they have all survived for half a month so far, but with this kind of mass farming, they probably will not last long.)

> **Reminder: do not use your main account!!!!**

### 1. In the Chrome browser, click "Load unpacked extension"; make sure Developer mode is enabled

![image](https://i0.hdslb.com/bfs/new_dyn/f6ecc1314583543aedb82bf0d950213e3747579686817540.png@1192w.webp)

### 2. Then open one.google.com/plans and follow the steps in the extension. First activate the 12-month one, and pay attention to the green prompt at the very top and the prompt in the bottom right corner

![image](https://i0.hdslb.com/bfs/new_dyn/5de4698ae0cd2a371a1ecb3e6727a8823747579686817540.png@1130w_1760h.webp)

![image](https://i0.hdslb.com/bfs/new_dyn/33147e398928380c614b5ae85bd50a903747579686817540.png@1192w.webp)

![image](https://i0.hdslb.com/bfs/new_dyn/2544ad49e1db82fb90999fe3355e6fbd3747579686817540.png@92h.webp)

### 3. Then select the Pro plan and link a card (the card needs at least 1u for verification; basically any U-card works. Tested cards: starryblu/maya/bybit/mexc/China Merchants Mastercard/Bank of China 2233 Mastercard/bitEU/wise/savo cards all work). Before paying, be sure to check—the first step's first month must be 0 yuan

> PS: It should be noted that if a discount has already been given, as shown in the image below, there is a very high probability that you will need to pay for the first month of YouTube membership at checkout. Be careful not to get reverse-farmed. Normally it shows that you will only be charged next month.

![image](https://i0.hdslb.com/bfs/new_dyn/b24d7dc8773238dce8883de6ac8fb5a13747579686817540.png@1192w.webp)

![image](https://i0.hdslb.com/bfs/new_dyn/9b5d510ce927dc364d468eb82cc7182e3747579686817540.png@1046w_1590h.webp)

### 4. Then, if the subscription page no longer appears, do not worry, and do not cancel the subscription (actually, it does not matter even if you cancel it).

First switch the extension to six months, then re-enter the page, and then click to switch to annual billing.

The subscription page will appear again. Here it will show a payment date of 2028.5.5 (example date). Do not worry—this is actually still free, and you will not be charged until 2028.5.5. Use the same method again, switch to the next 6 months, and you can get 2 years of Pro membership.

![image](https://i0.hdslb.com/bfs/new_dyn/59a750f80e575523398a3cee77f0ae343747579686817540.png@1192w.webp)

> PS:
>
> Finally, be sure to cancel the subscription so you do not get reverse-farmed, because it comes with a monthly YouTube membership that requires payment. If you do not cancel, you will be reverse-farmed next month.

![image](https://i0.hdslb.com/bfs/new_dyn/c65340f450d8c110abd88de7f0faa99c3747579686817540.png@1192w.webp)

**Supplement from L-station bros:**

> Fy6666:
>
> YouTube Premium Individual Add On cannot be used. You can subscribe to the other items in this bundle separately. What should I do if it gives this prompt? I checked—it is because that YouTube membership is only available in these 6 countries: the US, Canada, Brazil, France, Germany, and Japan.

> aikavvak12una:
>
> If the account region is wrong, you can just add a US payment method first and then subscribe.
>
> The terms region of one of my alt accounts is even China 🤣

Just change the Play Store payment method; it has nothing to do with the Google account's region.

## Batch Version

**Google AI Pro (5 TB) Zero-Cost Two Years (US$0.00 -> 24 months) Fully Automatic Console**

> The above "zero-cost two years" is the project goal and does not represent a verified subscription result. The original description's "0 charges throughout the entire process" cannot be taken as a guarantee; actual costs and benefits are subject to the checkout page and upstream results.

### 1. Runtime Environment Requirements

1. Windows 10 / 11 system
2. Google Chrome browser installed (default path is fine)
3. Python 3.10 or higher installed (check Add Python to PATH during installation)
4. Network environment: enable a US proxy on the local machine, or fill in a proxy template on the left side of the console

### 2. Quick Start Steps

1. For first-time use, double-click to run: `1_首次运行_安装依赖并启动.bat` (1_First Run_Install Dependencies and Start.bat)
2. For daily use afterward, directly double-click: `2_启动控制台.bat` (2_Start Console.bat)
3. The browser will automatically open the console page: http://127.0.0.1:8765

### 3. Custom Payment Card Entry & Account Running Instructions

#### 1. Enter payment card (required)

- In the [Global Configuration and Inline Tax-Free Card Binding] area on the left side of the webpage, enter your own Visa or Mastercard foreign currency card:
  * Card number (16 digits)
  * Expiration date (month / year, e.g., 08 / 29)
  * Security code (3-digit CVC)
  * Cardholder's English name
  * Tax-free zip code is pre-filled as 97201 (Oregon, a US tax-free state) by default; no need to change it
- After filling in, click [💾 Save Configuration].
- Note: The script has built-in strict 0-yuan spending protection; it will only click subscribe when the checkout popup confirms US$0.00, resulting in 0 charges throughout the entire process.

#### 2. Batch import Google accounts

- Paste accounts in the [Batch Account Import Area] on the right side of the webpage (one per line). Any of the following formats are supported:
  * Email----Password----Recovery Email
  * Email----Password----Recovery Email----2FA Secret
  * Email----Password----2FA Secret
- Click [➕ One-Click Import Account List].

#### 3. Start fully automatic execution

- Click [▶ Execute] to the right of a single account or [▶ Batch Fully Automatic Execution] at the top.
- The script will automatically complete:
  - Step 1: Automatically log in to Google and pass recovery email / 2FA verification
  - Step 2: Inline tax-free card binding + first-tier 12-month free package (US$0.00)
  - Step 3: Stack second-tier 6-month free package (US$0.00 -> 18 months)
  - Step 4: Stack third-tier 6-month free package (US$0.00 -> 24 months cap)
  - Step 5: Automatically go to Google Play to cancel auto-renewal, lock in the 2-year expiry benefits, and take a screenshot for verification

### 4. Isolation and Sensitive Data

- The browser extension version is located in `extension/`, and the batch version is located in `batch/`; the two are stored in separate directories. The batch version's original startup script uses the current Python environment to install dependencies and does not provide an independent virtual environment, so it cannot be claimed that dependencies are fully isolated.
- The batch version uses an independent browser profile directory per account, but this does not equal a virtual machine or a security sandbox.
- Account passwords, 2FA secrets, payment card information, and browser login data are sensitive information; local configurations, browser profile directories, screenshots, logs, and caches should not be committed to the repository.

## Usage Entry Points

- **Browser Extension Version**: Open the Chrome extension management page, enable Developer mode, select "Load unpacked extension," and load the `extension` directory.
- **Batch Version**: Under Windows, enter the `batch` directory. For first-time use, run `1_首次运行_安装依赖并启动.bat`; afterward, run `2_启动控制台.bat`.

The two versions are used independently. This reorganization only adds repository layering and this page's introduction, without modifying the project source code.

Local account and payment configurations (`config*.json`), environment variable files, caches, and runtime data are not committed to the repository; please fill in the batch version's configuration locally.
