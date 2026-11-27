---
layout: default
title: PHM Remote Monitor 隱私權政策
---

# PHM Remote Monitor 隱私權政策

**更新日期：2026 年 11 月 26 日**

## 1. 適用範圍

PHM Remote Monitor 是研究用途的設備健康監測桌面程式。本政策說明它使用 Google OAuth 2.0 和 Google Drive API 時，如何存取、處理及儲存使用者資料。

## 2. 存取的資料及權限

經使用者同意授權後，應用程式可能存取：

- Google 帳號的電子郵件地址與識別資訊，用於管理及切換登入帳號。
- Google OAuth 存取與更新憑證，以維持使用者授權的 API 操作。
- 本應用程式建立、或由使用者授權存取的 Google Drive 特定檔案與資料夾資訊。
- 使用者選擇上傳、接收與同步的 TDMS 量測資料。

本應用程式使用 `openid`、`userinfo.email` 及 `drive.file` 授權範圍；它不要求使用者整個 Google Drive 的完整存取權限。

## 3. 使用目的

資料僅用於提供應用程式功能，包括：辨識登入帳號、上傳及接收 TDMS 資料、更新本機同步狀態，以及處理使用者要求的本機設備健康監測。應用程式不將 Google 使用者資料出售給廣告商，也不將其用於個人化廣告。

## 4. 資料儲存及傳輸

OAuth 授權憑證及帳號設定由桌面應用程式儲存在使用者電腦的本機應用程式資料目錄。

使用者選定的 TDMS 資料會依上傳設定傳送到 Google Drive；接收後的檔案、鏡像及同步狀態可能儲存在接收端電腦。

本介紹網站本身不提供 TDMS 上傳、接收或診斷功能。使用者應自行管理裝置存取安全及雲端資料夾的分享設定。

## 5. 資料分享

檔案經 Google Drive API 傳輸及儲存。其他帳號是否能存取檔案，取決於 Google Drive 的分享權限，以及各帳號授權本應用程式可存取的檔案範圍。

本應用程式不主動將 Google 使用者資料提供給第三方廣告商或資料經紀商。

## 6. 資料保留及刪除

使用者可透過 Google Drive 管理或刪除有權控制的雲端檔案，並視需要清除本機接收的 TDMS 資料與快取。

移除應用程式中的帳號設定，不一定同步刪除 Google Drive 檔案或所有本機資料。使用者應依需要分別檢查與刪除。

## 7. 撤銷授權

使用者可前往 [Google 帳號第三方連線管理](https://myaccount.google.com/connections) 撤銷 PHM Remote Monitor 的授權。撤銷後，相關雲端同步功能可能無法繼續使用，直到重新授權。

## 8. Google API 資料使用政策

本應用程式對透過 Google API 取得的使用者資料，遵守適用的 Google API Services User Data Policy，包括相關 Limited Use 規定，並將資料使用限制在提供已說明的應用程式功能所需的範圍。

## 9. 聯絡及政策更新

若資料存取、使用、儲存或分享方式有實質變更，本政策將配合更新。

專案問題回報：[PHM Remote Monitor GitHub Issues](https://github.com/YuyaoHung/phm-remote-monitor-site/issues)

如有隱私權、Google 帳號授權或資料刪除相關疑問，請透過電子郵件聯絡：[0975492085a@gmail.com](mailto:0975492085a@gmail.com)

[返回首頁](./)
