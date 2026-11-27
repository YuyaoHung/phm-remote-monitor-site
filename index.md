---
layout: default
title: PHM Remote Monitor
---

# PHM Remote Monitor

**設備健康監測與 TDMS 雲端資料同步系統**  
*Equipment Health Monitoring & TDMS Cloud Synchronization*

PHM Remote Monitor 是一套研究用途的桌面應用程式，提供設備量測資料的雲端上傳、接收及本機健康監測。系統以 Google Drive 作為不同電腦之間的資料中繼站；**這個網站僅提供系統與資料使用政策資訊，不處理 TDMS 上傳或診斷。**

## 主要功能

- **TDMS 雲端上傳：** 將使用者選擇的 TDMS 量測資料分段，上傳到具備授權的 Google Drive 位置。
- **雲端資料接收：** 從授權可存取的 Google Drive 位置接收資料片段，於本機建立資料鏡像。
- **設備健康監測：** 由桌面程式使用本機接收的量測資料進行狀態分析。
- **Google 帳號登入：** 透過 Google OAuth 2.0 取得使用者明確同意的權限。

## Google 帳號授權

本應用程式目前要求下列 Google OAuth 權限：

- `openid`：辨識登入帳號。
- `userinfo.email`：取得帳號的電子郵件地址。
- `drive.file`：存取本應用程式建立或使用者授權本應用程式存取的特定雲端檔案。

本應用程式不要求完整 Google Drive 存取權限。**成功登入不代表自動取得其他使用者的檔案或資料夾權限**；跨帳號共享仍受 Google Drive 分享權限與授權範圍限制。

## 使用流程

1. 在 PHM Remote Monitor 桌面程式中登入 Google 帳號。
2. 選擇具備存取權限的 Google Drive 位置。
3. 在測台端啟動 TDMS 上傳，在接收端下載並同步資料。
4. 使用本機診斷程式進行設備狀態監測。

## 研究用途聲明

本系統用於研究、實驗與開發測試，不應在缺乏額外驗證與安全機制的情況下，直接作為設備安全保護或自動停機的唯一依據。

## 隱私權與聯絡方式

請閱讀 [PHM Remote Monitor 隱私權政策](./privacy.html)，了解使用者身分、Google OAuth 憑證及 TDMS 量測資料的處理方式。

專案與問題回報：[GitHub 專案頁面](https://github.com/YuyaoHung/phm-remote-monitor-site/issues)

支援聯絡信箱：[0975492085a@gmail.com](mailto:0975492085a@gmail.com)
