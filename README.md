# 第 54 屆全國技能競賽網頁技術職類教學專案

本專案為第 54 屆全國技能競賽北區青少年組網頁技術職類（職類代號 J17）的練習作品與教學資源。

## 專案簡介

此專案包含基於第 54 屆全國技能競賽網頁技術職類試題開發的完整網站範例，適合作為技能競賽選手的學習教材與參考實作。

### 競賽資訊

- **競賽屆次**：第 54 屆全國技能競賽（民國 113 年 / 2024 年）
- **競賽組別**：青少年組
- **職類名稱**：網頁技術（Web Technologies for Junior）
- **職類代號**：J17
- **競賽區域**：北區分區技能競賽

## 專案結構

```
web54-j-main/
├── index.html          # 首頁 - 包含輪播與活動資訊
├── news.html           # 新聞頁面 - 新聞卡片展示與互動效果
├── business.html       # 業務頁面
├── tickets.html        # 購票頁面 - 表單與驗證碼功能
├── backend.php         # 後端處理 - 表單資料接收與資料庫操作
├── style.css           # 自訂樣式表
├── bootstrap.css       # Bootstrap CSS 框架
├── bootstrap.js        # Bootstrap JavaScript 框架
├── jquery.js           # jQuery 函式庫
├── img/                # 圖片資源資料夾
│   ├── slide-*.png     # 輪播圖片
│   ├── news-*.png      # 新聞圖片
│   ├── pro*.png        # 專案圖片
│   ├── icon_*.png      # 社群媒體圖示
│   └── logo*.png       # Logo 圖片
├── 試題/               # 官方試題資料夾
│   ├── 54-17_網頁技術_分區賽.pdf
│   └── README.md
└── README.md           # 本說明文件
```

## 技術內容

### 前端技術

- **HTML5**：網頁結構與語意標籤
- **CSS3**：
  - 自訂樣式設計
  - Bootstrap 4/5 框架應用
  - RWD 響應式設計
  - 動畫與過渡效果（hover 效果、圖片縮放）
- **JavaScript / jQuery**：
  - Bootstrap 輪播元件
  - 表單驗證
  - 動態驗證碼生成
  - 互動式 UI 效果

### 後端技術

- **PHP**：
  - 表單資料處理
  - PDO 資料庫連線
  - 資料驗證與安全性
  - 頁面跳轉與回饋訊息
- **MySQL 資料庫**：
  - 資料表設計
  - CRUD 操作（新增、查詢、更新、刪除）
  - SQL 語法應用

## 功能說明

### 1. 首頁 (index.html)
- 導覽列（Home / News / Business / Tickets）
- Bootstrap 輪播器，包含三張圖片與說明文字
- 活動資訊區塊
- 社群媒體圖示
- 頁尾版權資訊

### 2. 新聞頁面 (news.html)
- 新聞卡片展示
- 滑鼠 hover 時的視覺效果：
  - 文字陰影效果
  - 高度變化動畫
- CSS transition 動畫

### 3. 購票頁面 (tickets.html)
- Bootstrap 表單元件
- 表單欄位：
  - First name（名字）
  - Last name（姓氏）
  - Phone（手機號碼）
  - Password（會員密碼）
  - Verification（數字驗證）
- 動態驗證碼功能
- 表單驗證與錯誤處理

### 4. 後端處理 (backend.php)
- 接收 POST 表單資料
- PDO 連接 MySQL 資料庫
  - 資料庫名稱：`web54j`
  - 資料表：`tickets`
  - 預設帳號：`admin`
  - 預設密碼：`1234`
- 驗證碼比對
- 資料寫入資料庫
- 錯誤處理與訊息提示

## 環境建置與執行

### 系統需求

- PHP 7.0 或以上版本
- MySQL 5.7 或以上版本
- Apache 伺服器（或其他支援 PHP 的網頁伺服器）
- 建議使用 XAMPP 或 MAMP 整合環境

### 安裝步驟

1. **安裝 XAMPP**
   - 下載 XAMPP：https://www.apachefriends.org/
   - 安裝至預設路徑

2. **複製專案檔案**
   ```bash
   git clone https://github.com/richardrhg/web54-j-main.git
   cd web54-j-main
   ```
   - 將專案資料夾複製到 XAMPP 的 `htdocs` 目錄下
   - 例如：`C:\xampp\htdocs\web54-j-main\`

3. **設定資料庫**
   - 啟動 XAMPP Control Panel
   - 啟動 Apache 與 MySQL 服務
   - 開啟瀏覽器，前往 `http://localhost/phpmyadmin`
   - 建立資料庫 `web54j`
   - 建立資料表 `tickets`，結構如下：
     ```sql
     CREATE TABLE `tickets` (
       `id` INT(11) AUTO_INCREMENT PRIMARY KEY,
       `first_name` VARCHAR(50) NOT NULL,
       `last_name` VARCHAR(50) NOT NULL,
       `phone` VARCHAR(20) NOT NULL,
       `password` VARCHAR(255) NOT NULL
     ) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;
     ```

4. **修改資料庫連線設定**
   - 開啟 `backend.php`
   - 確認資料庫連線設定：
     ```php
     $connect = "mysql:host=localhost;charset=utf8;dbname=web54j;";
     $pdo = new PDO($connect, "admin", "1234");
     ```
   - 根據您的環境調整帳號密碼

5. **啟動網站**
   - 開啟瀏覽器
   - 前往 `http://localhost/web54-j-main/`
   - 開始瀏覽與測試

## 學習重點

### 競賽主題

依據第 54 屆全國技能競賽網頁技術職類（青少年組）技能範圍，本專案涵蓋：

1. **整體網站內容之資訊規劃與視覺設計**
   - 標誌圖形繪製
   - 網站版面設計
   - 網站顏色配置
   - 字體使用

2. **軟體使用**
   - 文字編輯器（Notepad++、Atom 等）
   - Chrome 開發者工具

3. **CSS 樣式表應用**
   - 客製化介面設計
   - 響應式網頁設計（RWD）

4. **XAMPP 軟體架設網站伺服器**
   - PHP 語言應用
   - 資料庫 CRUD 操作（插入、刪除、更新、查詢）
   - MySQL 資料庫整合

5. **資料庫操作**
   - 資料表設計
   - SQL 語法應用
   - PDO 連線技術

## 試題資源

### 已收錄試題

本專案 `試題/` 資料夾收錄：

- **54屆分區賽青少年組-J17網頁技術-公開試題.pdf**
  - 試題主題：MATEA 茶飲店品牌及網頁設計
  - 競賽時間：4 小時
  - ⚠️ **重要**：本公開試題在競賽時得有百分之三十之調整

### ⚠️ 完整競賽試題

**完整競賽試題（非公開試題）** 未在官方網站公開發布。若需完整版試題，可依「歷屆技能競賽試題索取申請表」向技能檢定中心申請。

詳細資訊請參閱：[試題/README.md](試題/README.md)

### 試題索取管道

資料來源：[第 53 屆分區技能競賽正式賽試題公告頁面](https://www.wdasec.gov.tw/News_Content.aspx?n=BE1CD914D1A8176B&s=01B884205BB9BBC3&sms=FDDD385F34312990)

- **電子郵件**：angelchien18@wda.gov.tw
- **傳真號碼**：04-22520440
- **郵寄地址**：408281 台中市南屯區黎明路二段 501 號 6 樓  
  勞動部勞動力發展署技能檢定中心技能競賽科收
- **服務電話**：04-22595700 分機 512
- **申請說明**：申請表審核後將於 2 日內以電子檔寄出

### 官方資源

- [勞動部勞動力發展署技能檢定中心](https://www.wdasec.gov.tw/)
- [技能競賽主題網站](https://skillsweek.wdasec.gov.tw/)
- [試題資料下載](https://www.wdasec.gov.tw/Content_List.aspx?n=BE1CD914D1A8176B)

## 注意事項

1. **教學用途**：本專案為教學與練習用途，並非官方標準答案
2. **資料庫安全**：實際應用時請加強密碼加密與 SQL Injection 防護
3. **帳號密碼**：練習時請勿使用真實的個人資訊
4. **版權聲明**：試題版權屬於勞動部勞動力發展署技能檢定中心

## 授權

本專案程式碼採用 MIT License 授權，試題內容版權歸勞動部勞動力發展署技能檢定中心所有。

## 貢獻者

- **原作者**：richardrhg
- **專案用途**：第 54 屆全國技能競賽北區青少年組網頁技術職類教學

## 相關連結

- GitHub 專案：https://github.com/richardrhg/web54-j-main
- 全國技能競賽官方網站：https://www.wdasec.gov.tw/
