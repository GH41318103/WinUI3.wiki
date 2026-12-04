# WinUI 3 開發技術知識庫

本知識庫彙整基於 **Windows App SDK (WinUI 3)** 之原生 Windows 桌面應用程式開發規範，涵蓋 **C# (.NET)** 與 **C++ (C++/WinRT)** 雙語言架構設計、底層運行機制與使用者介面實作技術文件。

---

## 知識庫架構導覽

### 1. 語言與核心架構
針對雙技術棧的底層原理、執行緒模型與軟體工程設計模式：
* **[[C# 語法 & 架構]]**：
  * **非同步與並行處理**：TAP 非同步模型（`async`/`await`）與 `DispatcherQueue` UI 執行緒排程。
  * **現代化 MVVM 架構**：`CommunityToolkit.Mvvm` 原始碼產生器、相依性注入（DI）與 `{x:Bind}` 編譯時期強型別繫結。
* **C++ / WinRT 語法 & 架構** *(建議新增頁面)*：
  * **Windows Runtime 投影機制**：標準 C++17/20 與 COM 元件的無縫互通、智慧指標與生命週期管理。
  * **原生效能與協程**：C++20 Coroutines（`co_await`）非同步處理、IDL（`.idl`）介面定義與 MIDL 編譯流程。

### 2. [[Windows UI 程式庫 (WinUI 3)]]
涵蓋跨語言通用的 XAML 宣告式介面佈局、視覺系統與視窗管理：
* **Fluent Design 視覺系統**：Mica 與 Acrylic 系統背景材質、主題資源字典（`ThemeDictionaries`）與動態深淺色切換。
* **高效能佈局與控制項**：`Grid`、`NavigationView`、`ItemsRepeater` 等核心元件之虛擬化渲染與 `ControlTemplate` 樣式覆寫。
* **視窗與系統原生整合**：`AppWindow` API 視窗狀態控制、自訂標題列（Custom TitleBar）拖曳區域定義與原生 Win32 API 互通（P/Invoke / 原生標頭檔呼叫）。

---

## 技術棧選型與架構對照

本儲存庫依不同應用場景與效能需求，提供對應的技術實作參考：

| 比較維度 | C# (.NET) | C++ (C++/WinRT) |
| :--- | :--- | :--- |
| **適用場景** | 快速開發、企業級應用、複雜業務邏輯與資料驅動介面 | 極致效能要求、低記憶體佔用、底層系統工具與既有 C/C++ 函式庫整合 |
| **非同步模型** | `Task` / `async` / `await` | `winrt::Windows::Foundation::IAsyncAction` / C++20 `co_await` |
| **資料繫結前置作業** | 直接使用屬性與 `[ObservableProperty]` 特性 | 需透過 MIDL（`.idl`）檔案定義 Runtime Class 介面與屬性 |
| **部署模式** | Framework-dependent 或 Self-contained (.NET Runtime) | 原生機器碼編譯（無需額外託管執行時期，啟動速度極快） |

---

## 開發環境與系統需求

建置與執行本儲存庫中之 C# 與 C++ 範例專案，需符合以下開發環境規格：

| 項目 | 最低需求 / 建議規格 |
| :--- | :--- |
| **作業系統** | Windows 10 版本 1809 (Build 17763) 或更新版本（建議使用 Windows 11） |
| **整合開發環境** | Visual Studio 2022 (17.8+) 或更新版本 |
| **必要工作負載** | **1.** .NET 桌面開發<br>**2.** 使用 C++ 的桌面開發<br>**3.** Windows 應用程式開發（包含 C# 與 C++ 的 Windows App SDK 範本） |
| **編譯器與框架** | .NET 8.0+ / MSVC v143+ (支援 C++20) / Windows App SDK 1.5+ |

---

## 官方技術參考資源

* [Windows App SDK 官方技術文件 - Microsoft Learn](https://learn.microsoft.com/zh-tw/windows/apps/windows-app-sdk/)
* [C++/WinRT 官方開發人員指南](https://learn.microsoft.com/zh-tw/windows/apps/develop/cpp-winrt/intro-to-using-cpp-with-winrt)
* [WinUI 3 Gallery 官方控制項範例庫](https://share.google/jXVZOfUBsj8fPgENp)

