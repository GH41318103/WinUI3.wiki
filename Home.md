# Windows UI 程式庫（WinUI 3）技術筆記與專案實作

本專案致力於探索與實作微軟現代原生桌面開發框架 **WinUI 3**，結合 **C++/WinRT** 原生效能與 **XAML** 宣告式介面設計，打造高效能的 Windows 桌面應用程式。

---

## 什麼是 WinUI？

**Windows UI 程式庫（WinUI）**（早期稱為 UWP XAML 或 WinRT XAML）是微軟專為 Windows 平台打造的原生使用者介面（UI）API，屬於 **Windows Runtime（WinRT）** 程式設計模型的核心部分。

### 核心技術演進
* **與作業系統解耦（WinUI 3）**：透過 **Windows App SDK**（原代號 *Project Reunion*），將 UI 框架從作業系統中獨立抽離。開發者不需等待使用者更新 Windows，即可在舊版系統上使用最新的 Fluent Design 控制項。
* **融合 Win32 與 UWP 優勢**：打破過去 UWP 的沙盒限制，讓傳統桌面程式（Win32）擁有完整系統權限的同時，也能享有現代化的 Windows 11 原生視覺體驗。
* **原生 C++ 高效能**：底層直接以 **C++** 編寫，支援透過 **C++/WinRT** 編譯為純原生機器碼（Native Code），無需經過 .NET 轉譯層即可直接呼叫系統底層 API（同時也支援 C# 開發）。

---

## 框架架構比較

WinUI 承襲了微軟 XAML 生態系的語法與 API 命名邏輯，但在底層實作上有本質上的突破：

| 比較項目 | WinUI 3 (WinRT XAML) | WPF / Silverlight |
| :--- | :--- | :--- |
| **底層實作語言** | **原生 C++**（Windows Runtime 元件） | **C#**（.NET Framework / .NET） |
| **主要開發語言** | **C++（C++/WinRT）**、C# | C#、Visual Basic |
| **執行環境依賴** | 原生機器碼執行，無需強制依賴 .NET 環境 | 高度依賴 .NET 執行環境（CLR） |
| **系統更新綁定** | **否**（隨 Windows App SDK 獨立打包與更新） | 隨 .NET 版本走，缺乏現代原生視覺更新 |
| **支援作業系統** | Windows 10 (1809+) 與 Windows 11 | 僅限 Windows（WPF）/ 已淘汰（Silverlight） |

---

## 開發環境需求

若要編譯與執行本專案中的範例，請確保具備以下環境：
* **作業系統**：Windows 10 版本 1809（組建 17763）或更新版本（建議 Windows 11）
* **開發工具**：Visual Studio 2022（需勾選「使用 C++ 的桌面開發」與「Windows 應用程式 SDK C++ 範本」）
* **套件依賴**：Windows App SDK（最新穩定版）

---

## 專案文件導覽（Wiki）

更多詳細的架構解析與實作筆記，請參閱本專案的 **[Wiki 頁面](../../wiki)**：
* [架構設計：C++/WinRT 與 XAML 互動機制](../../wiki)
* [介面佈局：Mica 材質與多欄式視窗設計](../../wiki)
* [狀態管理：MVVM 模式在 C++ 中的實作](../../wiki)
