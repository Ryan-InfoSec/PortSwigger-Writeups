# [難度] 題目名稱 (例如：[Apprentice] SQL injection vulnerability in WHERE clause)

* **漏洞類型**：SQL Injection
* **難度**：Apprentice / Practitioner / Expert
* **完成日期**：YYYY-MM-DD
* **題目連結**：[PortSwigger Lab Link](貼上網址)

## 1. 題目目標 (Goal)
簡述這題需要達成什麼條件（例如：利用 SQL 注入繞過登入驗證，以 `administrator` 身分登入）。

## 2. 漏洞原理與分析 (Analysis)
說明為什麼會發生這個漏洞？輸入點在哪裡？後端可能是如何處理這段輸入的？
* 觀察到網址參數 `category` 直接拼接進 SQL 查詢語句中。

## 3. 解題步驟 (Exploitation Steps)
1. 開啟 Burp Suite 攔截 `/filter?category=Gifts` 的請求。
2. 在參數後方加上單引號 `'`，發現伺服器回傳 `500 Internal Server Error`，確認存在注入點。
3. 構造 Payload：`Gifts' OR 1=1--` 並進行 URL 編碼。
4. 送出封包，成功顯示未公開的商品，完成實驗。

![Burp Suite 截圖](./images/你的截圖檔名.png)

## 4. 關鍵 Payload
```sql
' OR 1=1--
