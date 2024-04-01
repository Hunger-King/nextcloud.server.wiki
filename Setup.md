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

<b style="font-weight:normal;" id="docs-internal-guid-6e1ad609-7fff-7906-928b-1f46e0c8aa0b"><ol style="margin-top:0;margin-bottom:0;padding-inline-start:48px;"><li dir="ltr" style="list-style-type:decimal;font-size:11pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;" aria-level="1"></li></ol><div dir="ltr" style="margin-left:0pt;" align="left">
來源 | https://github.com/nextcloud/server
-- | --
分支(branch) | master
提交(commit) | 821800941b937c1bb0d5c20c707ba67521265288
提交日期 | 2023/12/26
同步日期 | 2023/12/26
版本 | 28.0.1
版本日期 | 2023/12/26

</div></b>

第一筆元件
<b style="font-weight:normal;" id="docs-internal-guid-8c33d891-7fff-e870-f8e9-f29b79e7b7de"><div dir="ltr" style="margin-left:0pt;" align="left">
組建名稱 | admin_audit
-- | --
版本控制系統 | Git
來源碼儲存庫 | git@dev.steps.tw:ru8tp6/nextcloud.server.git
儲存庫分支 | i18n
翻譯檔案格式 | gettext PO 檔
翻譯檔案遮罩 | translationfiles/*/admin_audit.po
儲存庫推送URL | git@dev.steps.tw:ru8tp6/nextcloud.server.git
推送分支 | i18n
單語的基底語言檔 |  
新翻譯的模板 | translationfiles/templates/admin_audit.pot
語言篩選 | ^(zh_TW)$

</div></b>

來源儲存庫相同
如果使用的儲存庫來源相同，則可以使用以下方式建立(需先建立第一筆元件)
替換 {組件名稱}
<b style="font-weight:normal;" id="docs-internal-guid-272cc16b-7fff-405b-cce7-560053d99471"><div dir="ltr" style="margin-left:0pt;" align="left">
組建名稱 | {組件名稱}
-- | --
版本控制系統 | Git
來源碼儲存庫 | weblate://{專案}/{第一筆元件}
儲存庫分支 | i18n
翻譯檔案格式 | gettext PO 檔
翻譯檔案遮罩 | translationfiles/*/{組件名稱}.po
儲存庫推送URL |  
推送分支 | i18n
單語的基底語言檔 |  
新翻譯的模板 | translationfiles/templates/{組件名稱}.pot
語言篩選 | ^(zh_TW)$

</div></b>

還原步驟：
json to po

使用內建開發docer環境
```bash
cd .devcontainer
docker-compose up -d
```
安裝套件
```bash
apt udpate
apt install gettext
apt install pip
apt install php-xml
```

產生pot
https://github.com/nextcloud/docker-ci/tree/master/translations/translationtool
```bash
php translationtool.phar create-pot-files
```

製作po
```bash
cp -a translationfiles/templates translationfiles/zh_TW

# 執行自製腳本
sh pot2po.sh
```

把json放入po
```bash
python python/jsonToPo.py
```

po to json(js)
translationtool.phar檔案要放在專案的根目錄
```bash
php translationtool.phar convert-po-files
```