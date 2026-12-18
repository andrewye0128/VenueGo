# VenueGo

觀察現有國民運動中心的網站，發現官方網站與場地預約系統多採分離式設計，容易造成資訊不一致、操作流程不連貫，以及預約體驗不佳等問題。

為改善上述問題，VenueGo 以資訊整合與使用者體驗為核心，將官方網站、場地預約、訂單管理、線上金流、電子票券及場館營運管理整合至單一平台，打造一套兼具操作便利性、資訊一致性與營運管理效率的運動場館預約平台。

## 專案介紹

VenueGo 是一套運動場館線上預約平台，採用 ASP.NET Core 10 與 Vue 3 開發，主要由**會員前台**與**管理後台**兩部分組成，提供從場地查詢、時段預約、訂單付款、入場驗票到場館營運管理的完整服務流程。

- **會員前台**：提供場地與時段查詢、線上預約、訂單管理、綠界金流付款、動態 QR Code 電子票券及場地使用評論等功能。
- **管理後台**：提供場館員工管理場地、會員、預約、訂單、電子票券、會員評論及最新消息等功能，並支援櫃台代客預約與 QR Code 掃描驗票。

系統透過自動化背景排程處理預約逾期、付款對帳、票券結算及評論預審等作業，減少人工操作，提升場館營運與管理效率。

本專案為全端工程師就業養成班期末專題，由 5 位成員共同開發，依據業務功能劃分為以下子系統：

| 模組 | 子系統 | 負責範圍 |
| --- | --- | --- |
| F1 | 會員管理 | 會員帳號、身分驗證、會員資料管理 |
| F2 | 場地管理 | 運動類型、場地、價格及開放時段管理 |
| F3 | 預約與交易管理 | 場地預約、訂單及付款管理 |
| F4 | 報到與票券管理 | 電子票券、QR Code 驗票、入場及離場管理 |
| F5 | 營運管理 | 會員評論審核、資訊刊登 |

## 技術架構

### 後端

- **.NET 10**：系統開發平台
- **ASP.NET Core MVC**：管理後台開發
- **ASP.NET Core Web API**：提供會員前台 RESTful API
- **Entity Framework Core 10**：ORM 資料存取，採用 Database-First 開發模式
- **SQL Server**：關聯式資料庫
- **Cookie Authentication**：管理後台員工身分驗證
- **JWT Authentication**：會員前台身分驗證
- **ECPay**：綠界第三方金流串接
- **QRCoder**：產生入場 QR Code
- **Hosted Services**：自動化背景排程
- **OpenAPI、Scalar／Swagger**：API 文件與測試介面（僅於開發環境啟用）

### 管理後台

- **Razor View**：伺服器端網頁渲染
- **Bootstrap 5**：UI 元件與響應式版面設計
- **jQuery／AJAX**：畫面互動與非同步資料交換

### 會員前台

- **Vue 3**：前端框架與元件化開發
- **Vite**：開發伺服器與前端建置工具
- **Vue Router**：前端路由管理
- **Pinia**：全域狀態管理
- **Nuxt UI**：UI 元件庫
- **Tailwind CSS**：樣式設計與響應式版面配置
- **Axios**：HTTP 請求與 API 串接
- **Zod**：表單與資料驗證

### 測試與自動化

- **xUnit v3**：單元測試框架
- **NSubstitute**：測試替身與相依物件模擬
- **Shouldly**：測試結果斷言
- **GitHub Actions**：自動化編譯、單元測試及前端建置

單元測試統一於 `VenueGo.Tests` 專案進行管理。

## 核心功能

### 會員前台

- **會員帳號**
  - 會員註冊與登入
  - 忘記密碼與 Email 密碼重設
  - 個人資料維護

- **場地瀏覽**
  - 依運動類型瀏覽場地與相關資訊

- **場地預約**
  - 選擇運動類型、場地、日期及預約時段
  - 即時查詢場地時段狀態與每日剩餘可預約格數
  - 由後端統一進行預約金額試算
  - 填寫預約資料並建立預約
  - 依預約日期提供適用的付款方式（線上付款／現場付款）及付款期限

- **線上付款**
  - 串接綠界 ECPay 第三方金流
  - 付款完成後自動產生入場電子票券

- **會員中心**
  - 我的預約：預約紀錄查詢、狀態篩選、關鍵字搜尋、明細查看及取消預約
  - 訂單與付款：訂單明細查看、付款期限倒數及前往付款
  - 我的票券：電子票券查詢與動態 QR Code 入場憑證
  - 我的評論：場地使用後的評論撰寫與紀錄查詢

- **資訊專區**
  - 最新消息
  - 常見問題（FAQ）
  - 關於我們

### 管理後台

- **儀表板**
  - 後台管理首頁

- **場地管理**
  - 運動類型管理
  - 場地基本資料管理
  - 場地價格設定
  - 場地開放時段設定

- **資訊刊登**
  - 最新消息管理
  - 常見問題管理

- **預約管理**
  - 預約列表：預約紀錄查詢、預約狀態與付款狀態篩選，以及依訂單編號或預約編號進行關鍵字搜尋
  - 預約明細：查看預約與訂單資訊，並依角色權限執行付款確認、取消及作廢等操作
  - 代客預約：提供五步驟引導式操作流程，協助櫃台員工處理現場或電話預約（選擇會員 → 選擇場地 → 選擇日期 → 選擇時段 → 確認預約）

- **會員管理**
  - 會員資料查詢與維護

- **票券管理**
  - 電子票券查詢
  - 透過攝影鏡頭掃描會員動態 QR Code 進行票券驗證
  - 入場及離場紀錄管理

- **評論管理**
  - 會員評論查詢與審核
  - AI 輔助評論預審

- **系統設定**（限管理員）
  - 員工帳號管理
  - 角色與權限管理

- **背景排程**
  - 預約逾期處理：自動將超過付款期限且尚未付款的預約標記為逾期，並釋放場地時段
  - 付款對帳：定期向綠界查詢付款處理中的交易，確認實際付款結果
  - 票券結算：場地使用時段結束後，自動結算票券狀態（已完成／未使用失效／超時）
  - 評論預審：定期將待審核的會員評論交由 AI 進行初步分析，協助後續人工審核

## 安裝與啟動方式

### 1. 下載專案

透過 Git 將專案下載至本機：

```bash
git clone https://github.com/andrewye0128/VenueGo.git
cd VenueGo
```

以下操作除非另有說明，皆從儲存庫根目錄執行。

### 2. 建立資料庫

本專案採用 Entity Framework Core **Database-First** 開發模式，資料庫結構由 SQL Server 管理，未使用 EF Core Migrations。

1. 向專案維護者取得資料庫初始化 SQL 腳本（未包含於本儲存庫）。
2. 使用 SQL Server Management Studio（SSMS）連線至本機 SQL Server。
3. 執行初始化腳本，建立資料庫、資料表及測試資料。

> [!WARNING]
> 完整初始化腳本會刪除並重新建立資料庫，執行前請確認連線目標為本機開發資料庫，避免造成既有資料遺失。
>
> 本專案未使用 EF Core Migrations，請勿執行 `dotnet ef migrations add`。

### 3. 建立本機設定檔

資料庫連線字串、金鑰及第三方服務憑證等敏感資訊不納入版本控制，請複製設定範本建立本機設定檔：

```bash
cp VenueGo/appsettings.Local.example.json VenueGo/appsettings.Local.json
```

若使用 Windows PowerShell，亦可執行：

```powershell
Copy-Item VenueGo/appsettings.Local.example.json VenueGo/appsettings.Local.json
```

開啟 `VenueGo/appsettings.Local.json`，依照本機開發環境填寫以下設定：

| 設定項目 | 說明 |
| --- | --- |
| `ConnectionStrings:DefaultConnection` | SQL Server 資料庫連線字串 |
| `Jwt:Key` | 前台會員 JWT 簽章金鑰 |
| `QrSigning:Key` | 入場 QR Code 簽章金鑰 |
| `SmtpSettings` | Email 寄送服務的 SMTP 設定 |
| `Frontend:BaseUrl` | 會員前台網址，用於產生密碼重設等相關連結 |
| `Ecpay` | 綠界金流特店資料及付款結果通知網址 |

> [!IMPORTANT]
> `appsettings.Local.json` 已透過 `.gitignore` 排除於版本控制之外，請勿將真實的資料庫連線字串、金鑰、密碼或第三方服務憑證提交至 GitHub。

### 4. 啟動後端

可選擇以下任一方式啟動 ASP.NET Core 後端專案。

- **Visual Studio**
  1. 開啟 `slnVenueGo.slnx` 方案檔。
  2. 選擇 `https` 啟動設定檔。
  3. 按下 `F5` 啟動專案。

- **.NET CLI**

  於儲存庫根目錄執行：

  ```bash
  dotnet run --project VenueGo --launch-profile https
  ```

後端啟動完成後，可透過以下網址存取相關服務：

| 服務 | 網址 |
| --- | --- |
| 管理後台 | https://localhost:7078 |
| API 文件（Scalar） | https://localhost:7078/scalar |

API 文件僅於開發環境啟用。

### 5. 啟動會員前台

確認後端已正常啟動後，另外開啟一個終端機，於儲存庫根目錄執行：

```bash
cd VenueGo/Front-Web
npm install
npm run dev
```

啟動完成後，開啟終端機顯示的網址。

| 服務 | 預設網址 |
| --- | --- |
| 會員前台 | http://localhost:5173 |

開發環境透過 Vite Proxy 將前台 `/api` 請求轉發至後端 `https://localhost:7078`。

因此，請保持後端與前端服務同時運行，以確保會員前台能正常存取 API 及相關資料。

### 6. 執行單元測試

本專案使用 xUnit v3、NSubstitute 及 Shouldly 進行單元測試，以驗證業務邏輯及功能正確性。

於儲存庫根目錄執行：

```bash
dotnet run --project VenueGo.Tests
```

## 開發環境

| 工具 | 版本／說明 |
| --- | --- |
| Visual Studio | 支援 .NET 10 的版本，需安裝 ASP.NET 與網頁開發工作負載 |
| .NET SDK | 10.x |
| SQL Server | 關聯式資料庫伺服器 |
| SQL Server Management Studio（SSMS） | 資料庫管理與 SQL 查詢工具 |
| Node.js | 22.x（22.18 以上）或 24.x（24.12 以上），以 `Front-Web/package.json` 的 `engines` 設定為準 |
| npm | 前端套件管理工具，隨 Node.js 安裝 |
| Visual Studio Code | 建議用於 Vue 前端開發 |
| Git | 版本控制與分支管理 |
| GitHub | 程式碼託管與團隊協作，成員於各自的功能分支開發，並透過 Pull Request 合併至 `dev` 分支 |
