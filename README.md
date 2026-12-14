# rsa-aes-ssh-exercises

資訊安全課程筆記與 Python Notebook，示範 RSA／AES 混合加解密及 SSH 公鑰交換主題。

## 專案導覽與使用方式

`rsa-aes/RSA-AES.ipynb` 為加解密範例，`SSH Authentication and Public-key Distribution.ipynb` 記錄 SSH 主題。

```powershell
python -m pip install jupyter pycryptodome
jupyter notebook
```

開啟對應筆記本，確認工作目錄後依儲存格順序執行。RSA／AES 範例包含金鑰產生、讀取輸入、加密與解密步驟，教材中的檔案名稱保留於原有說明。重現時使用自行產生的測試金鑰與測試資料。

## 既有專案說明

# security-class

RSA-AES 混合加密
檔案:
RSA-AES.ipynb : 主程式檔  
private.pem : rsa私鑰  
public.pem : rsa公鑰  
encrypted_data.bin : aes 金鑰和內容  
name.txt 輸入  
  
執行:  
ipynb 檔案依序執行  
利用 pycryptodome 套件  
其分為三部分，第一部分為生成 rsa 公私鑰，並將其分別儲存。  
第二部分，輸入檔案加密，取出公鑰，建立aes金鑰，利用rsa加密，再利用aes加密檔案，並將結果輸出存檔中。  
第三部分，解密，讀取金鑰解鎖，輸出txt內容。  

結果:  
經過加解密，檔案內容並不會被修改。 

SSH Authentication and Public-key Distribution:



![image](https://github.com/southdog0311/rsa-aes-ssh-exercises/assets/75650097/8eda7605-5034-4b37-954d-408b9312ec98)

## 文件依據

本文件依公開主分支的目錄、既有文件與可讀取原始碼整理。上述指令與操作流程尚待實際環境驗證。

[GitHub 專案](https://github.com/southdog0311/rsa-aes-ssh-exercises)
