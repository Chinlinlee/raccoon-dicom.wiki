# 從 0 開始部屬 Raccoon
## 下載 Raccoon
- 進到 [Raccoon-DICOM](https://github.com/Chinlinlee/raccoon-dicom) 的 GitHub
### Use git
```bash
git clone https://github.com/cylab-tw/raccoon.git
```
### Download ZIP
![image](https://user-images.githubusercontent.com/49154622/236482211-a976d3a6-443e-4bc8-8934-80ec21aa0d14.png)

> ⚠️請自行做解壓縮的動作喔！

## 安裝所需軟體
### 環境所需
以下是 Raccoon 列出的需求軟體，接下來會一項一項進行安裝。
- [Node.js](https://nodejs.org/zh-tw/download) >= 16
- [Mongodb](https://www.mongodb.com/try/download/community) >= 4
- [Imagemagick](https://imagemagick.org/script/download.php)

### 安裝 Node.js 16
- [點此下載 Node.js 16 版本安裝檔](https://nodejs.org/download/release/v16.20.0/node-v16.20.0-x64.msi)
- 打開下載的 `node-v16.20.0-x64.msi`

![image](https://user-images.githubusercontent.com/49154622/236499884-fa642d85-52da-400e-96a9-2ef9eb182a27.png)

- 點擊 Next

![image](https://user-images.githubusercontent.com/49154622/236484013-15e9cdba-e8e7-47b3-bd0f-e63982a4047c.png)

- 勾選 `I accept the terms in the License Agreement` 並點擊 Next

![image](https://user-images.githubusercontent.com/49154622/236484068-7892b762-e8cb-4102-b462-6cbc605457a9.png)

- **選擇安裝目錄**並點擊 Next

![image](https://user-images.githubusercontent.com/49154622/236484132-ac3eac5e-1a7b-4e21-9723-b4ee4219318b.png)

- 點擊 Next

![image](https://user-images.githubusercontent.com/49154622/236484210-56599c0f-4928-4e8c-8645-ace6dc83bce8.png)

- 點擊 Next

![image](https://user-images.githubusercontent.com/49154622/236484429-57f22f37-eacd-4e94-a5b7-390cb89eec42.png)

- 點擊 Install

![image](https://user-images.githubusercontent.com/49154622/236484658-e44012a3-483f-433b-8be3-6615a36c044e.png)

#### 測試是否安裝完成
開啟 cmd (命令提示字元)，並輸入 node -v，出現 v16.20.0 就代表完整安裝成功囉！

![image](https://user-images.githubusercontent.com/49154622/236499777-8c053649-9017-47bb-a098-b1a1a9c28018.png)


### 安裝 MongoDB
- 進到 MongoDB主頁，網址：https://www.mongodb.com/try/download/community
- 選擇 Version → `4.4.21`，`Platform` → `Windows`，`Package` → `msi` 並點擊 Download

![image](https://user-images.githubusercontent.com/49154622/236500530-0a54eb24-d129-4f23-a061-4cb39ef01b11.png)

- 打開下載的 `mongodb-windows-x86_64-4.4.21-signed.msi`

![image](https://user-images.githubusercontent.com/49154622/236500743-67feca07-f8e8-40c2-92ed-02b59cef7cb1.png)

- 點Next

![image](https://user-images.githubusercontent.com/49154622/236500844-12fe61a7-4895-48c8-9739-f36418de61b3.png)

- 將 `I accept the terms in the License Agreement` 打勾

![image](https://user-images.githubusercontent.com/49154622/236500904-fc0b1dda-6b59-4ba7-8551-37cda69e0b2b.png)

- 選擇 Complete

![image](https://user-images.githubusercontent.com/49154622/236500947-7981d72a-ae48-4e8c-bdb2-a77bcb2e4c6a.png)

- 設定 Data Directory (資料存放位置) 以及 Log Directory (紀錄存放位置)，選擇完畢後按 Next

![image](https://user-images.githubusercontent.com/49154622/236501004-aa9d5045-f76b-47a6-bd22-87efde381268.png)

- 安裝 MongoDB Compass

![image](https://user-images.githubusercontent.com/49154622/236501025-a262ec70-6b90-4e2b-98aa-d79deff57c49.png)

- 點擊 Install

![image](https://user-images.githubusercontent.com/49154622/236501069-ef6c13b2-0bf1-4b43-868f-ae040bd62df0.png)

- 安裝完畢囉！

![image](https://user-images.githubusercontent.com/49154622/236501222-5940691f-1264-4e4a-b277-0baddb11be10.png)

#### 創建使用者帳號
由於 Raccoon-DICOM 內的 MongoDB 連接需要帳號密碼，您必須創建 MongoDB 的帳號密碼以讓 Raccoon-DICOM 正常運作。
- 打開 MongoDB Compass
- 在 New Connection 的 connection string 輸入以下內容，並點擊 Connect

```bash
mongodb://localhost:27017
```

![image](https://user-images.githubusercontent.com/49154622/236501408-6e8f2de7-e210-4fc5-a689-30611600fa9e.png)

- 點開下方的 `>_MONGOSH`

![image](https://user-images.githubusercontent.com/49154622/236501469-29e00407-a9ce-4735-9fbf-bf5900a6f9c0.png)

- 輸入以下指令切換到 admin 資料庫
```bash
use admin;
```

![image](https://user-images.githubusercontent.com/49154622/236501573-27d25a7d-58b0-4d2d-80f1-376da370c46f.png)

- 輸入以下指令創建 root 帳號

> **Warning**
> ⚠️請自行更改成安全的帳號以及密碼！

```bash
db.createUser({
    user : "root",
    pwd : "root" ,
    roles : [{role : "root" , db:"admin"}]
});
```
> 出現 { ok: 1 } 就代表創建成功囉！

### 安裝 ImageMagick
- 進到 ImageMagick 下載頁面，網址：https://imagemagick.org/script/download.php
- 點擊 `Windows Binary Release` 跳轉到 Windows 下載相關的段落

![image](https://user-images.githubusercontent.com/49154622/236501838-3d3ea957-0e34-4e97-a318-51040d2ca9c9.png)

- 點擊第一項 `ImageMagick-7.1.0-27-Q16-HDRI-x64-dll.exe` 下載

![image](https://user-images.githubusercontent.com/49154622/236501885-394fcb02-20f2-424d-afd5-1230667a823d.png)

- 開啟下載的 `ImageMagick-7.1.0-27-Q16-HDRI-x64-dll`

![image](https://user-images.githubusercontent.com/49154622/236501961-84e2b3ae-8c1b-44d1-aaa9-1b14c7530236.png)

- 選擇 `I accept the agreement` 並點擊 Next

![image](https://user-images.githubusercontent.com/49154622/236502012-bbb7916e-b9ee-4185-9720-ae6fb354becb.png)

- 點擊 Next

![image](https://user-images.githubusercontent.com/49154622/236502042-b413630d-3413-4dca-a59a-cf5e5e016a2b.png)

- 選擇安裝目錄，並點擊 Next

![image](https://user-images.githubusercontent.com/49154622/236502088-65574950-384f-4a7b-af52-d10823ec1605.png)

- 點擊 Next

![image](https://user-images.githubusercontent.com/49154622/236502117-84287ca5-e54d-4d54-b3c5-20471ab3f31c.png)

- 點擊 Next

![image](https://user-images.githubusercontent.com/49154622/236502154-5ab37b11-df09-4d74-81ac-214184af0ce0.png)
