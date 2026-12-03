# JJClab_HW14
參考筆記: https://github.com/wsunccake/sle15_notes/blob/master/content/ch4.md  
----------------------------  
# 練習 4. NIS：集中帳號 Client／Server 架設   
<img width="816" height="773" alt="image" src="https://github.com/user-attachments/assets/9f2aa1fb-bc29-436e-9bb2-85817bc55b1b" />  
<img width="813" height="776" alt="image" src="https://github.com/user-attachments/assets/925108f9-31ef-4f56-910d-af07798a99a2" />  
<img width="816" height="775" alt="image" src="https://github.com/user-attachments/assets/cbf6605a-8bbc-44eb-8d68-62aae1104c1b" />  
<img width="814" height="774" alt="image" src="https://github.com/user-attachments/assets/4a2e1c5b-ec86-4dd0-b8dc-7f1ccaf2af34" />    

目前沒有shadow檔案，故只建立 passwd 和 group Map  
## Server端確認  

<img width="818" height="256" alt="image" src="https://github.com/user-attachments/assets/a89a685f-ef05-478e-8eba-198d0c06201b" />
<img width="814" height="434" alt="image" src="https://github.com/user-attachments/assets/f1e28c26-ebe6-4f41-a0a7-50ec29387963" />  

## Client端確認  
<img width="835" height="434" alt="image" src="https://github.com/user-attachments/assets/cfbeee36-be15-41f3-882f-8b247ae2ef8e" />
確認 Server 的 NIS 服務可以從網路上存取  

## YaST 設定 NIS Client  
<img width="831" height="720" alt="image" src="https://github.com/user-attachments/assets/e058e565-c54c-482f-ab01-b3c0b12911e9" />
<img width="844" height="450" alt="image" src="https://github.com/user-attachments/assets/76abe524-f4cc-4914-9596-d3eeedcde10b" />

------------------------------------
# 練習 5. ：使用 YaST 架設 NFS Server

## 建立共享目錄及測試檔案
<img width="779" height="234" alt="image" src="https://github.com/user-attachments/assets/0e7a5ae7-e0e3-4d0a-b21e-fc879ee1fc1d" />

## 開啟 YaST NFS Server
<img width="775" height="720" alt="image" src="https://github.com/user-attachments/assets/7110a18b-d473-4fd4-8c9a-3b851da3eefd" />  

Add Directory，輸入 /srv/nfs/shared_data  

<img width="778" height="764" alt="image" src="https://github.com/user-attachments/assets/5dce9f4f-8a2f-44e2-84fc-6ca2eb3483de" />

主機欄位輸入 192.168.146.0/24，Options 選擇 rw,sync,root_squash  

<img width="777" height="388" alt="image" src="https://github.com/user-attachments/assets/a97804ae-a160-4632-a69c-2d2bbfb3ab8d" />

## 完成 Server 防火牆設定與寫入權限

<img width="776" height="378" alt="image" src="https://github.com/user-attachments/assets/c0865b1c-2601-430c-8536-4e20998cfb6d" />

## NFS Client 掛載與驗證

<img width="835" height="758" alt="image" src="https://github.com/user-attachments/assets/31e760ab-dd4a-4b91-ae91-c179de0ef9ea" />

vers=4 指定使用 NFSv4；_netdev 告訴系統這是網路檔案系統，開機時應考慮網路就緒順序

<img width="844" height="292" alt="image" src="https://github.com/user-attachments/assets/23bf4598-c811-4415-9cb9-e79461518766" />

驗證確實讀取"Hello from sle15-b NFS Server"

## 驗證 NIS 與 NFS 整合寫入

<img width="831" height="196" alt="image" src="https://github.com/user-attachments/assets/4fedb895-4186-4ed7-b8b1-a64334e13f96" />

<img width="773" height="129" alt="image" src="https://github.com/user-attachments/assets/520da704-5da7-4365-87ea-65a579a02bc9" />

<img width="847" height="57" alt="image" src="https://github.com/user-attachments/assets/49482e19-4ed1-4366-b212-9d084f9689d3" />

## 驗證 fstab 與重新掛載

<img width="838" height="238" alt="image" src="https://github.com/user-attachments/assets/7998d360-87bf-4752-bd59-8984ccd7785a" />

------------------------
# 結果統整

| 項目 | sle15-b | sle15-a |
|---|---|---|
| IP | 192.168.146.100/24 | 192.168.146.129/24 |
| 最終角色 | Server | Client |
| NIS | Master Server | Client |
| NFS | Server | Client |

| 設定項目 | 目前設定／成果 |
|---|---|
| NIS Master | sle15-b |
| NIS Server IP | 192.168.146.100 |
| NIS Domain | sle15domain |
| Server 帳號來源目錄 | /var/yp/lab-src/ |
| 帳號來源檔 | /var/yp/lab-src/passwd |
| 群組來源檔 | /var/yp/lab-src/group |
| NIS Map 目錄 | /var/yp/sle15domain/ |
| 已建立的 Maps | passwd.byname、passwd.byuid、group.byname、group.bygid、ypservers |
| 測試帳號 | nislab |
| UID / GID | 26000 / 26000 |
| Client 綁定 Server | 192.168.146.100 |
| RPC Port | TCP／UDP 834 |
| 允許來源 | 127.0.0.0/8、192.168.146.0/24 |

| 設定項目 | 目前設定／成果 |
|---|---|
| NFS Server | sle15-b |
| Server IP | 192.168.146.100 |
| Server 共享目錄 | /srv/nfs/shared_data |
| NFS Client | sle15-a |
| Client 掛載目錄 | /mnt/nfs_share |
| 遠端來源 | 192.168.146.100:/srv/nfs/shared_data |
| 允許掛載網段 | 192.168.146.0/24 |
| 匯出選項 | rw,sync,root_squash |
| 掛載選項（fstab） | rw,noatime,_netdev |
| 實際 NFS 版本 | NFSv4.2 |
| NFS 服務 Port | 2049/tcp |
| 共享目錄擁有者 | UID/GID 26000:26000 |
| Server 檔案系統 | XFS |
