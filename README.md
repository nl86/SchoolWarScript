# schoolwar-bot

「全台學校領土戰」自動遊玩腳本（Python + `undetected-chromedriver` / Chrome）。

腳本會自動偵測本機 Google Chrome 版本並啟動 `undetected-chromedriver` 前往遊戲頁面，**等使用者手動完成 Cloudflare／Turnstile 真人驗證**後，自動選擇「台中一中」並開始自動攻擊／補血。

> 僅供個人學習與測試使用。使用自動化程式可能違反遊戲規則，請自行評估風險並遵守網站規範。

## 功能

- 使用 **`undetected-chromedriver`** 啟動 Chrome，自動偵測本機 Chrome 主版本號並載入 `certifi` SSL 憑證（避免 macOS Python 憑證錯誤與 ChromeDriver 版本不符）
- 開啟瀏覽器後等待使用者手動通過 Cloudflare／Turnstile 驗證（`#humanBox`），**不會嘗試自動繞過**
- 自動搜尋並選擇「台中一中」（地圖資料名稱為「臺中一中」）
- 自動關閉「怎麼玩」、私訊、每週戰報等彈窗；「滅校通知」（`#wipe`）改在背景關閉，不中斷連點
- 支援三種遊玩模式（`--mode`）：
  - `balanced`（預設）：我方據點血量低於門檻（預設 `35%`）時優先補血，其餘時間攻擊
  - `attack`：純攻擊模式（不補血）
  - `heal`：純補血模式
- 攻擊時優先挑選**目前畫面內**血量最少的可攻擊據點（`.node.can`），免去跨縣市拖曳；遇到「🛡️ 保護罩中」等不可操作狀態時會立即略過並切換下一個目標
- 點擊「攻擊／補血」按鈕的預設間隔為 **0.05～0.12 秒**隨機，採用 **Chrome DevTools Protocol（`Input.dispatchMouseEvent`）** 原生滑鼠事件與輕量快照快速路徑（`FAST_SNAP_JS`），大幅降低連點延遲與瀏覽器卡頓
- 自動拖曳與縮放地圖（`#zin`／`#zout`），把目標據點移進可點擊區域；連續選不到時自動暫時略過換目標
- 出現「動物點名」圖形驗證（`#checkBox`）→ 隨機點選項，失敗就重試直到通過

## 環境需求

| 項目 | 說明 |
|---|---|
| Python | 3.9 以上（建議 3.11～3.13） |
| 套件 | `selenium>=4.6`、`undetected-chromedriver>=3.5.5`、`setuptools`、`certifi` |
| 瀏覽器 | Google Chrome（會自動偵測主版本號下載對應 ChromeDriver） |
| 桌面環境 | 需要手動完成真人驗證，因此需要圖形介面（不建議 `--headless`） |
| aiohttp | 只有跑 `mock_server.py` 本地測試時需要 |

## 安裝

```bash
# 安裝所需套件（建議使用 python3 -m pip 確保裝在同一個 Python 環境）
python3 -m pip install -r requirements.txt
```

## 使用方式

```bash
# 均衡模式（預設：血量低於 35% 才補血，其餘攻擊）
python3 schoolwar_bot.py

# 純攻擊模式
python3 schoolwar_bot.py --mode attack

# 調整補血門檻（例如低於 50% 就補血）
python3 schoolwar_bot.py --heal-threshold 0.5
```

若瀏覽器出現 Cloudflare／Turnstile 驗證畫面，請**手動完成驗證**；驗證通過後腳本會自動選校並開始遊玩。按 `Ctrl+C` 可中止並關閉瀏覽器。

> **小技巧**：啟動後可在 Chrome 視窗中手動縮放或移動地圖到想進攻的區域，腳本會優先清完畫面內所有可攻擊據點。

### 參數

| 參數 | 預設 | 說明 |
|---|---|---|
| `--url` | `https://schoolwar.yunhaigames.com/` | 遊戲網站網址 |
| `--school` | `台中一中` | 要加入的學校（搜尋時會自動嘗試「臺」／「台」寫法） |
| `--mode` | `balanced` | 遊玩模式：`balanced`（均衡）、`attack`（純攻擊）、`heal`（純補血） |
| `--min-delay` | `0.05` | 每次點擊後的最短間隔（秒） |
| `--max-delay` | `0.12` | 每次點擊後的最長間隔（秒） |
| `--heal-threshold` | `0.35` | 我方據點血量比例低於此值時優先補血（`0`～`1`，設 `0` 表示不優先補血） |
| `--captcha-retry-delay` | `0.5` | 圖形驗證每次隨機點選後，間隔多久再試下一次（秒） |
| `--target-lock` | `0` | 攻擊／補血目標鎖定秒數；`0` 表示持續到目標不可操作才重新選擇 |
| `--browser` | `chrome` | 固定使用 `undetected-chromedriver` 的 Chrome |
| `--profile-dir` | 無（每次使用乾淨的暫存 profile） | 指定瀏覽器設定檔資料夾，可保留 cookie／已選學校 |
| `--headless` | 關閉 | 不顯示瀏覽器視窗（僅供測試；無法手動完成 Turnstile） |
| `--window-size` | `1280x900` | 瀏覽器視窗大小 |

範例：

```bash
# 連到本地端測試伺服器
python3 schoolwar_bot.py --url http://localhost:8001/

# 保留登入狀態，下次不用重新驗證與選校
python3 schoolwar_bot.py --profile-dir ./bot-profile

# 純攻擊模式＋自訂點擊速度
python3 schoolwar_bot.py --mode attack --min-delay 0.04 --max-delay 0.08

# 提高補血門檻（血量低於 50% 就補）
python3 schoolwar_bot.py --heal-threshold 0.5

# 改成最多鎖定 30 秒；未指定時會持續鎖定到目標不可操作
python3 schoolwar_bot.py --target-lock 30
```

## 運作流程

1. 自動偵測本機 Google Chrome 主版本，啟動 `undetected-chromedriver`。
2. 等待頁面載入完成（選校頁出現或地圖資料載入）。
3. 若出現 `#humanBox` 真人驗證：等待使用者手動完成，完成後自動繼續。
4. 在選校頁輸入「臺中一中」→ 點選學校 → 按「插旗參戰」。
   - 過程中若真人驗證或彈窗突然擋住畫面，會暫停選校並回主迴圈等待，不會中斷程式。
5. 主迴圈：
   - 連點期間走輕量快照快速路徑（`FAST_SNAP_JS`），每 1 秒做一次完整地圖掃描以即時反應戰況。
   - 自動處理彈窗（`#howBox`、`#dmBox`、`#wbSplash`、`#wbBox`），背景關閉 `#wipe`。
   - 遇到保護罩或不可操作據點時，自動解析冷卻秒數加入黑名單並立即換目標。
   - 透過 CDP 原生滑鼠事件點擊 `#actBtn`，間隔隨機落在 `--min-delay`～`--max-delay`。
   - 每 20 次點擊在 log 顯示攻擊／補血次數與最近 20 次點擊間隔。

## 本地測試（可選）

`mock_server.py` 是一個極簡假後端（aiohttp），提供靜態網頁與 `/ws` 假遊戲，可在不連線到正式網站的情況下測試腳本。

```bash
# 終端機 1：啟動假後端（預設 port 8001）
python3 mock_server.py --port 8001 --captcha-every 25

# 終端機 2：執行腳本（可加 --headless）
python3 schoolwar_bot.py --url http://127.0.0.1:8001/ --headless
```

## 專案結構

```
schoolwar-bot/
├── schoolwar_bot.py   # 自動遊玩腳本（主程式）
├── mock_server.py     # 本地測試用假後端（aiohttp）
├── requirements.txt   # Python 套件需求
├── .gitignore
└── README.md
```

## 注意事項

- **真人驗證不會被自動繞過**：`#humanBox` 的 Turnstile 與 Cloudflare 驗證都必須由使用者手動完成。
- **macOS 多個 Python 環境**：安裝套件與執行腳本請使用同一個 `python3`（例如 `/usr/local/bin/python3 -m pip install -r requirements.txt`）。
- 網站的 DOM／class 若改版，腳本可能需要跟著調整。
