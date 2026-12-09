# [貼上題目完整英文名稱]

* **DIFFICULTY**：[Apprentice / Practitioner / Expert]
* **TOPIC**：[漏洞大分類，例如：Path Traversal]
* **FINISH DATE**：[YYYY-MM-DD]
* **LINK**：[PortSwigger Lab Link]([貼上題目網址])

## 1. Goal
[簡述這題的實驗目標，例如：利用 XXX 漏洞讀取機密檔案 / 繞過身分驗證。]

## 2. Analysis
1. [發現的輸入點或 API 路徑，例如：觀察到請求中的 `XXX` 參數。]
2. [漏洞成因，例如：後端未對輸入進行過濾或驗證，直接將參數帶入執行。]

## 3. Exploitation Steps
1. 開啟 Burp Suite 攔截 `[請求方法與路徑]` 的請求，並傳送至 **Repeater**。
2. 修改 `[參數名稱]` 參數，構造測試 Payload：`[輸入 Payload]`。
3. 送出請求後，確認伺服器回傳 `[狀態碼，如 200 OK]`，成功取得目標結果。
4. 回到瀏覽器確認實驗完成。

[在此處直接拖曳上傳 Burp Suite 截圖]

## 4. Key Payload

HTTP Request
ˋˋˋhttp
[GET / POST] [請求路徑與參數] HTTP/2
Host: YOUR-LAB-ID.web-security-academy.net

Plaintext
[貼上純粹的攻擊字串]


## 5. Remediation & Takeaways
防禦建議：

[寫出 1～2 點核心修復方式，例如：採用白名單驗證、參數化查詢、或路徑規範化檢查。]

學習心得：

[記錄這題學到的核心觀念、繞過技巧或需要注意的細節。]
