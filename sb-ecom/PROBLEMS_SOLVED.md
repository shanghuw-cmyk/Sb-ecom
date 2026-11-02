問題 1：查詢商品 API 回傳 500

- 日期：2026-11-02
- 狀況：專案啟動後，用 Postman 呼叫 GET /api/public/products，回傳 500 Internal Server Error
- 錯誤訊息：
  JdbcSQLSyntaxErrorException: Table "PRODUCT" not found (this database is empty)
- 怎麼查：
    - 看 IntelliJ Console 的錯誤訊息，判斷是資料表不存在
    - 搜尋 Console 中的 create table，發現啟動時沒有建表
- 試過但沒用的方法：（沒有就不寫）
- 解決方法：
  在 application.properties 加上 spring.jpa.hibernate.ddl-auto=update，
  重啟後 Console 出現 create table，再次呼叫 API 正常
- 學到什麼：
- 還不確定的地方：H2 預設應該會自動建表，之前沒建的原因還沒確定