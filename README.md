<p align="center"><img src="assets/icon.svg" width="112" alt="KabaSnip 圖示"></p>

# KabaSnip

Windows 截圖與螢幕錄影工具。按 <kbd>Win</kbd> + <kbd>Shift</kbd> + <kbd>S</kbd> 框選畫面，截圖會直接進剪貼簿，標註視窗也一起打開。

[下載](https://github.com/johnchu12/KabaSnip/releases/latest) ｜ [官方網站](https://kabasnip.com) ｜ [回報問題](https://github.com/johnchu12/KabaSnip/issues/new)

> 第一個版本還在準備，Releases 頁面目前沒有檔案。

## 功能

- **截圖**：框選範圍、單一視窗或整個螢幕。
- **標註**：筆刷、螢光筆、箭頭、文字、編號和馬賽克。畫錯可以復原，最多 32 步。
- **釘選**：把截圖釘在所有視窗上面，邊看邊做事。
- **擷取文字**：用 Windows 已安裝的語言套件辨識圖片裡的字，選取後複製。
- **錄影與剪輯**：按 <kbd>Win</kbd> + <kbd>Shift</kbd> + <kbd>R</kbd> 錄製螢幕，系統音訊和麥克風可以分開開關。停止後直接裁切、分段，存成 MP4、WebM 或 GIF。

馬賽克不能保證內容無法還原。要遮住密碼或個人資料，請直接裁掉。

## 系統需求

- Windows 11（64 位元）
- 程式介面為繁體中文
- 錄影需要另外安裝 FFmpeg。在終端機執行：

  ```powershell
  winget install Gyan.FFmpeg
  ```

## 安裝

1. 到 [Releases](https://github.com/johnchu12/KabaSnip/releases/latest) 下載最新版本和 `SHA256SUMS.txt`。
2. 照下一節核對檔案。
3. 執行 KabaSnip。

KabaSnip 目前沒有數位簽章，第一次執行時，Windows 可能會顯示「Windows 已保護您的電腦」。確認檔案核對無誤後，選「其他資訊」，再選「仍要執行」。

## 核對檔案

在下載資料夾開啟 PowerShell，把檔名換成你下載的檔案：

```powershell
Get-FileHash .\下載的檔案 -Algorithm SHA256
```

結果要和 `SHA256SUMS.txt` 裡同一個檔名的值相同，大小寫不影響。不同的話請不要執行，並[回報問題](https://github.com/johnchu12/KabaSnip/issues/new)。

請只從這個 GitHub 頁面下載。

## 回報問題

請用 [Issues](https://github.com/johnchu12/KabaSnip/issues/new) 回報錯誤或提出建議。回報錯誤時，請寫下 KabaSnip 版本、Windows 版本和重現步驟。Issues 是公開的，附圖前請先遮住個人資料。

## 使用條款

Copyright © 2026 johnchu12。保留所有權利。

你可以免費使用 KabaSnip。未經同意，不得轉售，也不得修改後散布。KabaSnip 依現況提供，不附任何保證。

這裡只提供說明、下載和問題回報，不包含原始碼。
