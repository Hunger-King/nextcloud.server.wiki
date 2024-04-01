本次專案建立翻譯流程與測試網站，使用 Weblate 與 Github 搭建翻譯平台，協助譯者與校閱者在翻譯、校閱過程中的溝通與作業。

## 工作平台簡介

### Weblate

Weblate 主要是整合版本控制（如：git）在網頁介面上編輯的翻譯工具且支援多格式的輸出，並可共用字彙庫，方便譯者達成翻譯一致信。

Weblate 使用 GNU GPLv3+ 方式授權釋出，本次專案使用「自行架設」方案建構翻譯平台。https://weblate.org/zh-hant/hosting/

目前主要開源軟體在地化使用 weblate 為翻譯平台：openSUSE, Mattermost, F-Droid, Tor Project … 與約 900 開源專案使用。https://hosted.weblate.org/projects/

### Github

GitHub 是一個線上軟體原始碼代管服務平台，使用 Git 作為版本控制軟體並支援建立私有倉庫。


## 翻譯平台建構

本次專案使用 Weblate (docker-compose) 版本建立，並依軟體基本需求，在 AWS EC2 建立一個 t4g.medium instance、Ubuntu 22.04.1 LTS（20 GB），並全程連線使用 TLS1.3（憑證發行商 Let's Encrypt）確保資料傳遞安全與避免網絡連線被攔截和竄改。

* AWS EC2：t4g.medium
* OS/Arch: Ubuntu 22.04.1 LTS, linux/arm64
* Docker Engine - Community: 20.10.21
* Weblate (docker-compose): 4.14.2 https://github.com/WeblateOrg/docker-compose

### Weblate 下載

本次專案使用 weblate (docker compose) 版本，可直接使用 git 將此版本下載。

```bash
git clone https://github.com/WeblateOrg/docker-compose.git
cd docker-compose
```

### Weblate 設定檔

調整以下設定檔至合適的資訊：

```yaml
version: '3'
services:
  weblate:
  image: weblate/weblate:latest
  ports:
    - 127.0.0.1:8787:8080
  environment:
    WEBLATE_DEBUG: 0
    WEBLATE_ADMIN_EMAIL: {admin mail}
    WEBLATE_ADMIN_PASSWORD: {admin password}
    WEBLATE_SERVER_EMAIL: {server admin mail}
    WEBLATE_DEFAULT_FROM_EMAIL: {sender mail}
    WEBLATE_EMAIL_HOST: email-smtp.us-east-1.amazonaws.com
    WEBLATE_EMAIL_HOST_USER: {AWS SES API Token}
    WEBLATE_EMAIL_HOST_PASSWORD: {AWS SES API Key}
    WEBLATE_TIME_ZONE: "Asia/Taipei"
    WEBLATE_SITE_DOMAIN: {website domain}
    WEBLATE_ENABLE_HTTPS: 1
    WEBLATE_REGISTRATION_OPEN: 0
    WEBLATE_WORKERS: 1
    CELERY_MAIN_OPTIONS: --concurrency=1
    CELERY_NOTIFY_OPTIONS: --concurrency=1
    CELERY_TRANSLATE_OPTIONS: --concurrency=1
```

### Weblate 啟動

設定檔完成後可以在 weblate 資料夾建立與啟動。

```bash
docker compose up –build
```

第一次執行需要等待些許時間初始化。

## 建立翻譯設定檔

### 來源

<b style="font-weight:normal;" id="docs-internal-guid-ef1893ce-7fff-dd4b-88d8-3307bb10ee01"><div dir="ltr" style="margin-left:0pt;" align="left">
來源 | https://github.com/nextcloud/server
-- | --
分支(branch) | master
提交(commit) | 821800941b937c1bb0d5c20c707ba67521265288
版本 | 28.0.1
日期 | 2023/12/26
</div></b>

### 翻譯
3.1.1. server
官方翻譯轉換工具：
https://github.com/nextcloud/docker-ci/tree/master/translations/translationtool

請下載「translationtool.phar」檔案，並放在專案根目錄。

安裝套件
```
apt udpate
apt install gettext
apt install pip
apt install php-xml
```

產生pot
```
php translationtool.phar create-pot-files
```

製作po
```
# 複製一份templates為zh_TW
cp -a translationfiles/templates translationfiles/zh_TW

# 執行自製腳本(會將zh_TW中的.pot改為.po)
sh pot2po.sh
```

將現有的json翻譯放入po檔 (正體中文)
```
python python/jsonToPo.py
```

如果po檔案有新翻譯，則使用此命令，可將po檔案轉回json
```
php translationtool.phar convert-po-files
```

server 組件清單
```
admin_audit
cloud_federation_api
comments
contactsinteraction
core
dashboard
dav
encryption
federatedfilesharing
federation
files
files_external
files_reminders
files_sharing
files_trashbin
files_versions
lib
lookup_server_connector
oauth2
provisioning_api
settings
sharebymail
systemtags
theming
twofactor_backupcodes
updatenotification
user_ldap
user_status
weather_status
workflowengine
```

Weblate 翻譯元件：
這邊已 admin_audit舉例，後續操作都一樣，建完上面清單的即可。
<b style="font-weight:normal;" id="docs-internal-guid-e2fc8b5c-7fff-eac9-ff7e-0757ce646217"><div dir="ltr" style="margin-left:0pt;" align="left">
組件名稱 | admin_audit
-- | --
檔案格式 | gettext PO 檔
檔案遮罩 | translationfiles/*/admin_audit.po
單語言的基底語言檔 |  
語言篩選 | ^(zh_TW)$
</div></b>

以此為範本，將上述清單建立組件
<b style="font-weight:normal;" id="docs-internal-guid-48b459d2-7fff-1b56-d1ec-190603b9351d"><div dir="ltr" style="margin-left:0pt;" align="left">
組件名稱 | {組件名稱}
-- | --
檔案格式 | gettext PO 檔
檔案遮罩 | translationfiles/*/{組件名稱}.po
單語言的基底語言檔 |  
語言篩選 | ^(zh_TW)$
</div></b>

### 建立Demo測試
環境：Ubuntu 22.04
工具：Docker、Docker-Compose

下載專案
```
git clone https://github.com/nextcloud/server.git
```

進入專案的子模組
```
cd ~/server/3rdparty
```

初始化和更新子模組
```
git submodule update --init
```

進入開發資料夾
```
cd ~/server/.devcontainer
```

運行docker
```
docker-compose up -d
```

訪問網站
```
瀏覽器輸入：localhost
```

安裝
```
安裝畫面可以選擇使用SQLite與PostgreSQL：
SQLite：就資料填一填就可以安裝了。
PostgreSQL：
Username: postgres
Password: postgres
Database: postgres
```

附註：
如果要重新安裝，請刪除或更名備份~/project/nextcloud.server/config/config.php。
注意：
要檢查 ~/project/data 底下的資料夾有沒有影響安裝。
例如：原本有一個steps使用者，重新安裝時，如果沒有刪除data底下的使用者資料夾，就會衝突無法新增steps使用者，導致無法安裝。