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


## 學到的小技巧
- commit 前用 IntelliJ 的差異對照（雙擊檔案或 Ctrl + D）確認改了什麼，
  避免把不小心改到的東西一起提交



## 2026-11-04 測分頁時，分頁參數沒有作用

### 405 Method Not Allowed（HttpRequestMethodNotSupportedException）
- 日期：11/04、11/11（第 2 次）
- 現象：Postman 回 405，console 出現 WARN `HttpRequestMethodNotSupportedException`
- 原因：路徑對了，HTTP 方法不對（11/11：網址是 `/categories/1`，方法還是 POST）
- 解法：改成 Controller 對應的方法（更新用 PUT、刪除用 DELETE）
- 提醒：方法和路徑要一起對，送出前先看方法





## 2026-11-04 GET 分頁回傳 400「NO category created till now.」

### 問題
把 method 改成 GET 後，送 `/api/public/categories?pageSize=1&pageNumber=1`，
回傳 400：
{
"message": "NO category created till now.",
"status": false
}

### 原因
Spring Boot 分頁的頁碼從 0 開始：
- pageNumber=0 → 第 1 頁
- pageNumber=1 → 第 2 頁

資料庫裡只有 1 筆分類，pageSize=1 時只有第 1 頁有資料，
所以 pageNumber=1（第 2 頁）是空的。
程式寫了「查出來是空的就丟例外」，所以回傳 400。

### 解法
測第 1 頁要用 pageNumber=0。

### 學到的
1. Spring Data 的頁碼從 0 開始，不是從 1。
2.  錯誤訊息如果是專案程式碼裡寫的（可以用 Ctrl+Shift+F 搜尋找到），
    就去看是哪個 if 條件成立才丟出錯誤，再想為什麼會成立。。


### 錯誤訊息從哪來
這句訊息寫在專案程式碼裡，不是 Spring Boot 內建的。
用 IntelliJ 的 Ctrl+Shift+F 搜尋「created till now」可以找到：

List<Category> categories = categoryPage.getContent();
if (categories.isEmpty()) {
throw new APIException("NO category created till now.");
}

意思是：這次查出來的清單是空的，就丟出錯誤，
錯誤再被處理例外的程式轉成 400 和上面那段 JSON。

### 原因
Spring Boot 分頁的頁碼從 0 開始：
- pageNumber=0 → 第 1 頁
- pageNumber=1 → 第 2 頁

資料庫裡只有 1 筆分類，pageSize=1 時只有第 1 頁有資料，
所以 pageNumber=1（第 2 頁）是空的，觸發了上面的 if。

### 解法
測第 1 頁要用 pageNumber=0。

### 學到的
1. Spring Data 的頁碼從 0 開始，不是從 1。
2. 錯誤訊息如果是專案程式碼裡寫的（可以用 Ctrl+Shift+F 搜尋找到），
   就去看是哪個 if 條件成立才丟出錯誤，再想為什麼會成立。


## 2026-11-04 新增分類時 description 沒有存進資料庫

### 問題
POST 新增分類時 Body 有送 description，但回傳和 GET 查詢都沒有 description。

### 原因
Controller 用 @RequestBody CategoryDTO 接收資料，
但 CategoryDTO 沒有 description 欄位。
Spring Boot 把 JSON 轉成 DTO 時，DTO 沒有的欄位會直接忽略、不會報錯，
所以 description 在第一步就被丟掉，資料庫存的是 null。

資料流程：
Postman Body（有 description）
→ CategoryDTO（沒有 description，被丟掉）
→ Category Entity（收到 null）
→ 資料庫（存成 null）

### 解法
在 CategoryDTO 加上 private String description;

### 學到的
1. Entity 和 DTO 的欄位要對得上，不然資料會默默不見。
2. JSON 裡多送的欄位，Spring Boot 預設不會報錯，只會忽略。



## 新增 Category 時送空名稱，回傳 500 而不是 400

**日期：** 2026-11-07

**情況：**
用 Postman 送 POST /api/admin/categories，Body 是 {"categoryName": ""}，
回傳 500 Internal Server Error。

**錯誤訊息（Console）：**
jakarta.validation.ConstraintViolationException:
Validation failed for classes [com.ecommerce.project.model.Category] during persist time
- propertyPath=categoryName, interpolatedMessage='Category name must contain atleast 5 characters'
- propertyPath=categoryName, interpolatedMessage='不得空白'

**原因：**
- Controller 有寫 @Valid @RequestBody CategoryDTO categoryDTO，
  但 @NotBlank 和 @Size 只寫在 Category（Entity），CategoryDTO 沒有。
- @Valid 只檢查 CategoryDTO，沒有規則可檢查，所以直接放行。
- Service 把 DTO 轉成 Category 後呼叫 save()，
  Hibernate 在存資料庫時（persist time）檢查 Category 的規則才失敗。
- 這個錯誤沒有被處理，所以回傳 500。

**解法：**
在 CategoryDTO 的 categoryName 加上：
@NotBlank
@Size(min = 5, message = "Category name must contain at least 5 characters")
（import 要選 jakarta.validation.constraints）

**結果：**
再送一次空名稱，回傳 400 Bad Request：
{"categoryName": "Category name must contain at least 5 characters"}

- 邊界值測試："Book"（4 個字）→ 400；"Phone"（5 個字）→ 201，符合預期

**學到的：**
- @Valid 只會檢查它後面那個物件身上的規則
- 使用者送進來的是 DTO，驗證規則要寫在 DTO 上
- persist = 把物件存進資料庫，save() 新增資料時就是在做 persist
- 看 ConstraintViolationException 要找 propertyPath（哪個欄位）和 interpolatedMessage（什麼原因）
- 500 = 伺服器沒處理好的錯誤；使用者送錯資料應該回 400
- @NotBlank：不能是 null、空字串、只有空格
- @Size(min = 5)：長度至少 5；遇到 null 會放行，所以要搭配 @NotBlan



## 查詢分類不帶參數，回傳 500

**日期：** 2026-11-07

**情況：**
用 Postman 送 GET /api/public/categories，沒有帶任何參數，
回傳 500 Internal Server Error。

**錯誤訊息（Console）：**
java.lang.IllegalArgumentException: Page size must not be less than one
at org.springframework.data.domain.PageRequest.of(...)
at com.ecommerce.project.service.CategoryServiceImpl.getAllCategories(CategoryServiceImpl.java:36)
at com.ecommerce.project.controller.CategoryController.getAllCategories(CategoryController.java:30)

**原因：**
- 沒帶參數時，Controller 會用 AppConstants 的預設值
- AppConstants.PAGE_SIZE 寫成 "0"
- PageRequest.of(pageNumber, pageSize, sort) 規定每頁筆數至少要 1，所以丟出錯誤
- 這個錯誤沒被處理，所以回傳 500

**解法：**
AppConstants.PAGE_SIZE 改成 "50"
（PAGE_NUMBER = "0" 不用改，頁碼從 0 開始，0 是第一頁）
順便修正 SORT_PRODUCTS_BY 的錯字："prodductId" → "productId"

**結果：**
重新啟動後再送一次，500 消失。
資料庫空的時候回傳 400 "NO category created till now."（程式設計的正常訊息），
新增分類後再查詢就能正常回傳列表。

**學到的：**
- IllegalArgumentException = 傳給方法的參數值不合法
- 看 stack trace：找第一個 com.ecommerce.project 開頭的行，就是自己程式出錯的位置
- @RequestParam 的 defaultValue 在沒帶參數時才會用到，預設值寫錯平常不容易發現
- PageRequest.of 的參數順序：(頁碼, 每頁筆數, 排序)


## 2026-11-11 錯誤訊息開頭多了一個空格

**症狀**
PUT /api/admin/categories/9999 回 404，message 是
" Category not found with categoryId: 9999"，開頭多一個空格。

**原因**
ResourceNotFoundException 第 22 行的 String.format 格式字串開頭多打了空格：
`" %s not found with %s: %d"`

**解法**
刪掉空格，改成 `"%s not found with %s: %d"`。

**學到什麼**
- String.format 的 %s 填字串、%d 填整數，依順序填入後面的值
- 格式字串裡的其他字元（包括空格）會原封不動出現在結果裡
- updateCategory 傳的第三個參數是 Long，所以用的是參數為 Long 的那個建構子（overloading）


## 2026-11-11 PUT 請求回 405（第二次）

**症狀**
console 出現 WARN HttpRequestMethodNotSupportedException。

**原因**
網址已改成 /api/admin/categories/1，但 Postman 方法還是 POST，
這個路徑沒有對應的 @PostMapping。（11/04 也發生過同類錯誤）

**解法**
把 Postman 方法切成 PUT。

**學到什麼**
Spring 要「方法 + 路徑」都對上才會進到 controller。送出前先看方法。


## @Transactional 沒有生效（2026-11-21）

**現象**
在 createCategoryWithTx() 加了 @Transactional，並在 save() 後面放 1/0 測試，
POST 回 500，但資料還是存進資料庫，沒有 rollback。

**原因**
@Transactional 要透過 Spring 的代理物件（外殼）呼叫才會生效。
Controller 呼叫的是 createCategory()（沒有 @Transactional），
它再用 this 呼叫同類別的 createCategoryWithTx()。
this 是真正的物件，不是外殼，所以外殼不知道這次呼叫，交易沒有開啟。

**解法**
把 @Transactional 加在 Controller 直接呼叫的 createCategory() 上，
並把兩個方法合併成一個。

**驗證**
- 加 1/0 → POST 500 → GET 查不到該筆資料（rollback 成功）
- 拿掉 1/0 → POST 201 → GET 查得到

**踩到的小坑**
改完程式沒有重新啟動，跑的還是舊程式，第一次測試結果才會不對。


## 關鍵字搜尋回傳 500

- **狀態**：已解決（2026/12/07）
- **錯誤訊息**：`java.lang.ClassCastException`，用 Postman 呼叫
  `GET /api/public/products/keyword/{keyword}` 回傳 500
- **怎麼查出來的**：Postman 只顯示 Internal Server Error，
  去 IntelliJ 主控台看錯誤訊息，找到 `ProductServiceImpl` 第 148 行
- **原因**：`ProductRepository` 的搜尋方法回傳 `List<Product>`，
  但 Service 用 `(Page<Product>)` 強制轉型，List 不能轉成 Page
- **解法**：把 Repository 方法的回傳型別改成 `Page<Product>`，
  並且傳入 `Pageable`，Service 拿掉強制轉型
- **學到什麼**：遇到 500 要先看主控台的錯誤訊息和行號；
  需要分頁時，Repository 要直接回傳 Page，不能事後強制轉型

## 搜尋成功卻回傳 302

- **狀態**：已解決（2026/12/07）
- **原因**：Controller 回傳 `HttpStatus.FOUND`，302 是轉址用的狀態碼
- **解法**：改成 `HttpStatus.OK`（200）
- **學到什麼**：查詢成功應該回 200，302 代表資源搬到別的網址


## 2026-12-07 HH:MM　.idea 資料夾被上傳到 GitHub

- **問題**：push 之後，發現 IntelliJ 的設定資料夾 `.idea/` 也被上傳到 GitHub。
- **原因**：`.idea/` 沒有寫進 `.gitignore`，而且已經被 Git 追蹤了。已經被追蹤的檔案，之後才寫進 `.gitignore` 也不會被忽略。
- **解決**：
  1. 在 `.gitignore` 加一行 `.idea/`
  2. `git rm -r --cached .idea`（只從 Git 移除，電腦裡的檔案還在）
  3. commit → push
- **學到**：`.gitignore` 只對「還沒被追蹤」的檔案有效；已經被追蹤的，要先用 `git rm --cached` 移除。







---

## 待改進1：頁碼超過範圍時的回應

### 現在的做法
「頁碼超過範圍」和「資料庫完全沒有分類」都回傳同一句
「NO category created till now.」，而且是 400。

### 問題在哪
訊息會誤導人：資料庫明明有分類，只是頁數翻過頭，
卻顯示「還沒建立任何分類」。

### 比較好的做法
頁碼超過範圍時回傳 200 和空的清單，前端看到空清單就知道這頁沒資料。

### 狀態
還沒改，先記著。


## 待改進2：新增分類時名稱前後的空格

### 現在的情況
新增分類時填 " the lord"（前面有空格），空格會被原封不動存進資料庫。

### 問題在哪
檢查名稱重複時，" the lord" 和 "the lord" 會被當成不同名稱，
可能新增出兩筆看起來一樣的分類。

### 比較好的做法
新增前先用 trim() 去掉名稱前後的空格，再檢查重複和存檔。

### 狀態
還沒改，先記著。