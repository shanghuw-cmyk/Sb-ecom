# sb-ecom — Spring Boot 電商後端 API

以 Spring Boot 開發的電商後端 RESTful API，提供商品分類與商品的管理功能。

## 功能

- 商品分類：新增、查詢、修改、刪除（CRUD），查詢支援分頁與排序
- 商品：新增、查詢、修改、刪除，關鍵字搜尋，圖片上傳
- 輸入驗證：使用 Bean Validation 檢查資料，格式錯誤時回傳 400
- 全域例外處理：找不到資料時回傳 404 與錯誤訊息

## 使用技術

- Java、Spring Boot
- Spring Data JPA、H2 資料庫
- Bean Validation
- ModelMapper（Entity 與 DTO 轉換）
- Maven
- Postman（API 測試）

## 專案架構

採用 Controller → Service → Repository 三層架構：

- Controller：接收請求、回傳回應
- Service：處理商業邏輯
- Repository：存取資料庫
- 
## API 列表

所有網址前面都是 `http://localhost:8080`。

### 商品分類

| 方法 | 網址 | 說明 |
|---|---|---|
| GET | /api/public/categories | 查詢所有分類（分頁、排序） |
| POST | /api/admin/categories | 新增分類 |
| PUT | /api/admin/categories/{categoryId} | 修改分類 |
| DELETE | /api/admin/categories/{categoryId} | 刪除分類 |

### 商品

| 方法 | 網址 | 說明 |
|---|---|---|
| POST | /api/admin/categories/{categoryId}/product | 在指定分類下新增商品 |
| GET | /api/public/products | 查詢所有商品（分頁、排序） |
| GET | /api/public/categories/{categoryId}/products | 查詢某個分類的商品（分頁、排序） |
| GET | /api/public/products/keyword/{keyword} | 用關鍵字搜尋商品（分頁、排序） |
| PUT | /api/admin/products/{productId} | 修改商品 |
| DELETE | /api/admin/products/{productId} | 刪除商品 |
| PUT | /api/products/{productId}/image | 上傳商品圖片 |

分頁與排序參數：`pageNumber`、`pageSize`、`sortBy`、`sortOrder`



## 如何執行

1. 下載專案
```
   git clone https://github.com/shanghuw-cmyk/Sb-ecom.git
```
2. 進入程式碼資料夾
```
   cd Sb-ecom/sb-ecom
```
3. 啟動
    - Windows：`mvnw.cmd spring-boot:run`
    - Mac / Linux：`./mvnw spring-boot:run`
4. 預設網址為 `http://localhost:8080`

本專案使用 H2 記憶體資料庫，重新啟動後資料會清空。

## 開發紀錄

這個專案的基礎是跟著線上課程完成的，之後我逐行理解程式碼，用 Postman 測試 API，並把開發中遇到的問題與解法記錄在 [PROBLEMS_SOLVED.md](sb-ecom/PROBLEMS_SOLVED.md)。