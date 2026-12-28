# ESP8266 感測器網頁顯示


## ⬇️ 展示與索引

- **本 repo**：https://github.com/alexkung19-glitch/esp8266-sensor-web
- **總覽與完整學習路徑**：https://github.com/alexkung19-glitch/esp8266-iot-coursework
- 本 repo 無 Release、未啟用 GitHub Pages；以下方 sketch 索引表為展示入口。

## 驗證狀態（誠實標示）

| 項目 | 狀態 | 說明 |
|---|---|---|
| 課程 sketch | ⚠️ 課程作品、未重測 | 2024 年課程作業整理版，未逐支實機重新編譯/燒錄驗證 |
| 帳密去敏 | ✅ 已檢查 | Wi-Fi 密碼、LINE token、Apps Script ID 已改佔位符，掃描未發現真實憑證 |
| LINE Notify 功能 | ❌ 服務已終止 | LINE Notify 已於 2025-03-31 終止，相關 sketch 現在無法照原方式運作 |
| 啟動檢查更新 | — 不適用 | 純 Arduino sketch，無可執行程式可檢查 GitHub Release |

大學時期（2024 年）ESP8266 / ESP32 IoT 課程作業的一部分，依主題自總覽 repo 拆分整理。讀取 DHT 溫濕度、可變電阻（VR）與超音波測距，並透過 ESP8266 架設的網頁即時顯示讀值。

> 所有 Wi-Fi 帳密、LINE Notify token、Google Apps Script ID 都已移除並改為佔位符，使用前請換成自己的設定，**不要把真實密碼或 token commit 進版控**。
> 總覽與完整學習路徑見 [esp8266-iot-coursework](https://github.com/alexkung19-glitch/esp8266-iot-coursework)。

## 包含的 sketch

| 作業 | 功能 | 主要函式庫 | 備註 |
|---|---|---|---|
| [8266WiFiDHT](sketches/8266WiFiDHT/8266WiFiDHT.ino) | DHT 溫濕度網頁顯示 | DHT sensor library | DHTPIN=2 |
| [sketch_mar29a](sketches/sketch_mar29a/sketch_mar29a.ino) | DHT 溫濕度網頁顯示 | DHT sensor library | DHTPIN=2；與 8266WiFiDHT 相近版本 |
| [8266WiFiVR](sketches/8266WiFiVR/8266WiFiVR.ino) | 可變電阻（VR）讀值網頁顯示 | ESP8266WiFi（核心） | VR 接 A0 |
| [8266_ultrasonic](sketches/8266_ultrasonic/8266_ultrasonic.ino) | 超音波測距網頁顯示 | ESP8266WiFi（核心） | Trig=0、Echo=2 |

## 使用方式

1. 安裝 Arduino IDE，並在「開發板管理員」安裝 ESP8266 開發板套件，選擇對應開發板（例如 NodeMCU / Wemos D1 mini）。
2. 依索引表安裝需要的函式庫（第三方函式庫未隨附，請從 Arduino 函式庫管理員或官方 GitHub 取得）。
3. 打開 sketch，把佔位符換成自己的設定：
   - `YOUR_WIFI_SSID` / `YOUR_WIFI_PASSWORD`：Wi-Fi 名稱與密碼
   - `YOUR_LINE_NOTIFY_TOKEN`：LINE Notify token（見下方終止服務提醒）
   - `YOUR_GOOGLE_APPS_SCRIPT_ID`：Google Apps Script 部署 ID（Sheets 上傳用）
4. 依各 sketch 註解與索引備註接線（腳位以程式碼常數為準），上傳後開 Serial Monitor（多數為 115200）看 IP 與讀值。

## 安全與服務提醒

- 不要把真實 Wi-Fi 密碼、token、Apps Script ID 寫死後公開上傳；本 repo 已全數改為佔位符。
## 相關 repo

- 總覽：[esp8266-iot-coursework](https://github.com/alexkung19-glitch/esp8266-iot-coursework)（全部 20 支作業索引與學習路徑）
