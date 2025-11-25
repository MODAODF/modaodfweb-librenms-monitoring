# MODAODFWEB 服務的 LibreNMS 監控

監控 MODAODFWEB 服務狀態並在異常時發送警報以進行即時應對。

<https://gitlab-test.infra.ossii.com.tw/brlin/modaodfweb-monitoring>  
[![pre-commit 框架已引入標誌](https://img.shields.io/badge/pre--commit-已引入-brightgreen?logo=pre-commit&logoColor=white "敝專案使用 pre-commit 框架來檢查潛在問題")](https://pre-commit.com/)

## 建置說明

參閱下列說明以建置本解決方案：

### 先決條件

建置本解決方案前，您應先確保下列條件均已滿足：

* 已安裝一 LibreNMS 監控系統
* LibreNMS 監控系統可透過網路存取 MODAODFWEB 服務
* 運行 MODAODFWEB 服務的伺服器已新增於 LibreNMS 監控系統中
* LibreNMS 監控系統已設定警報傳送機制（例如電子郵件、簡訊等）
* 您有 LibreNMS 監控系統的伺服器管理員權限
* LibreNMS 監控系統的伺服器須已安裝下列軟體：
    + [Python](https://www.python.org/) 第三版的近期版本（本產品於 3.9 版測試通過）  
      提供監控程序的執行環境
    + [Requests Python 程式庫](https://pypi.org/project/requests/)  
      用於對 MODAODFWEB 服務的 metrics API 發出 HTTP 請求
    + [urllib3 Python 程式庫](https://pypi.org/project/urllib3/)  
      用於關閉 SSL 憑證驗證的警告訊息
* 您需要有 MODAODFWEB 服務的管理員身份驗證資訊，以便讓監控程序能夠存取服務的 metrics API

### 建置流程

1. 於本產品的[釋出頁面](https://gitlab-test.infra.ossii.com.tw/brlin/modaodfweb-librenms-monitoring/-/releases)下載部署包。
1. 將部署包上傳至 LibreNMS 監控系統的伺服器。
1. 於 LibreNMS 伺服器的命令列界面執行下列命令解開部署包：

    ```bash
    tar xf /path/to/modaodfweb-monitoring-X.Y.Z.tar.gz
    ```

   請將 `/path/to/modaodfweb-monitoring-X.Y.Z.tar.gz` 佔位字替換為實際的部署包路徑。
1. **以 root 身份**執行下列命令建立 Nagios 外掛程式目錄（如尚未建立）：

    ```bash
    mkdir -p /path/to/nagios/plugins
    ```

   請將 `/path/to/nagios/plugins` 佔位字替換為實際的 Nagios 外掛程式目錄路徑：

    + Debian 系 Linux 作業系統： `/usr/lib/nagios/plugins`
    + RedHat 系 Linux 作業系統： `/usr/lib64/nagios/plugins`

1. **以 root 身份**執行下列命令將解開的 [`check_modaodfweb` 監控程序](check_modaodfweb)安裝至 Nagios 外掛程式目錄：

    ```bash
    install \
        --owner root \
        --group root \
        --mode 0755 \
        --verbose \
        /path/to/modaodfweb-monitoring-X.Y.Z/check_modaodfweb /path/to/nagios/plugins/
    ```

   請將：

    + `/path/to/modaodfweb-monitoring-X.Y.Z` 佔位字替換為實際的部署包解開目錄路徑。
    + `/path/to/nagios/plugins/` 佔位字替換為實際的 Nagios 外掛程式目錄路徑：
        - Debian 系 Linux 作業系統： `/usr/lib/nagios/plugins/`
        - RedHat 系 Linux 作業系統： `/usr/lib64/nagios/plugins/`

1. **以 LibreNMS 服務身份**執行下列命令啟用 Nagios 服務監控支援：

    ```bash
    lnms config:set show_services true
    ```

1. **以 LibreNMS 服務身份**執行下列命令設定 Nagios 外掛程式目錄路徑：

    ```bash
    lnms config:set nagios_plugins /path/to/nagios/plugins
    ```

   請將 `/path/to/nagios/plugins` 佔位字替換為實際的 Nagios 外掛程式目錄路徑：

    + Debian 系 Linux 作業系統： `/usr/lib/nagios/plugins`
    + RedHat 系 Linux 作業系統： `/usr/lib64/nagios/plugins`

1. 於 LibreNMS 的 Web 管理界面的導覽列點選 Services > Add Service 選項開啟 Add Service 頁面：

   ![Add Service 頁面開啟示意畫面截圖](doc-assets/add-service-entrypoint.png "Add Service 頁面開啟示意畫面")
1. 於 Add Service 頁面中，依序設定下列欄位：
    + Name: `MODAODFWEB 服務監控`
    + Device：選取運行 MODAODFWEB 服務的伺服器
    + Check Type：選取 modaodfweb
    + Parameters：根據實際 MODAODFWEB 服務的部署環境填入監控程序參數（以空白字元分隔；如參數包含空白字元需用單引號或雙引號括起來）：
        - （必填）`--username <USERNAME>`  
          指定 MODAODFWEB 服務的管理員帳號使用者名稱
        - （必填）`--password <PASSWORD>`  
          指定 MODAODFWEB 服務的管理員帳號密碼
        - （必填）`--port <PORT>`  
          指定 MODAODFWEB 服務的監聽通訊埠號（預設值： `443`（啟用 SSL/TLS 時）、`9980`（未啟用 SSL/TLS 時））
        - `--timeout <SECONDS>`  
          指定監控程序的逾時秒數（預設值： `10`）
        - `--ssl`
          使用 SSL/TLS 加密連線
        - `--insecure`  
          使用 SSL/TLS 加密連線時停用 SSL/TLS 憑證驗證（如 MODAODFWEB 服務使用LibreNMS 伺服器不信任之自簽憑證，請加入此參數）
        - `--warning <PERCENTAGE>`  
          指定記憶體使用率警告閾值百分比（例如 `80` 表示 80%）
        - `--critical <PERCENTAGE>`  
          指定記憶體使用率嚴重閾值百分比（例如 `90` 表示 90%）

   ![服務新增示意畫面截圖](doc-assets/add-service.png "服務新增示意畫面")
1. 點擊 Add Service 頁面下方的 Add Service 按鈕以完成服務監控的新增操作，過至多 5 分鐘後 LibreNMS 即會開始監控 MODAODFWEB 服務的狀態。

   您可於 Devices 清單 > \_MODAODFWEB 伺服器\_ > Services 頁面查看服務監控的狀態，點擊該頁面的 Details 連結可查看各監控指標的歷史數據圖表：

   ![服務監控歷史數據圖表示意畫面截圖](doc-assets/service-details.png "服務監控歷史數據圖表示意畫面")
1. 於 LibreNMS 的 Web 管理界面的導覽列點選 Alerts > Alert Rules 選項進入 Alert Rules 頁面：

   ![Alert Rules 頁面進入方式示意畫面截圖](doc-assets/alert-rules-entrypoint.png "Alert Rules 頁面進入方式示意畫面")
1. 點擊頁面左上方之 Create new alert rule 按鈕新增下列警報規則：

    + MODAODFWEB 服務異常（警告）
        - Rule name: `MODAODFWEB service warning`
        - 於表達式編輯器的下拉式選單選取 `services.service_type` 選項，運算子選擇 `equal` 然後數值欄位輸入 `modaodfweb`，接著點擊右上角 Add rule 按鈕新增第二個條件，於表達式編輯器的下拉式選單選取 `services.service_status` 選項，運算子選擇 `equal` 然後數值欄位輸入 `1`
        - Severity: `Warning`

      ![新增 MODAODFWEB 服務異常（警告）警報規則示意畫面截圖](doc-assets/add-service-warning-alert-rule.png "新增 MODAODFWEB 服務異常（警告）警報規則示意畫面")
    + MODAODFWEB 服務異常（緊急）
        - Rule name: `MODAODFWEB service critical`
        - 於表達式編輯器的下拉式選單選取 `services.service_type` 選項，運算子選擇 `equal` 然後數值欄位輸入 `modaodfweb`，接著點擊右上角 Add rule 按鈕新增第二個條件，於表達式編輯器的下拉式選單選取 `services.service_status` 選項，運算子選擇 `equal` 然後數值欄位輸入 `2`
        - Severity: `Critical`

      ![新增 MODAODFWEB 服務異常（緊急）警報規則示意畫面截圖](doc-assets/add-service-critical-alert-rule.png "新增 MODAODFWEB 服務異常（緊急）警報規則示意畫面")

   接著點擊頁面下方的 Save Rule 按鈕以完成警報規則的新增操作。

   於 MODAODFWEB 服務發生異常時，LibreNMS 即會根據上述警報規則發送對應嚴重性等級的警報通知：

    ![警報通知示意畫面截圖（以 Rocket.Chat 為例）](doc-assets/alert-notification-example-rocketchat.png "警報通知示意畫面（以 Rocket.Chat 為例）")

   您亦可於 Alert > Notifications 頁面查看相關資訊：

    ![警報通知清單示意畫面截圖](doc-assets/alert-notifications-page.png "警報通知清單示意畫面")

## 維運說明

以下說明與本解決方案相關之維運細節：

### 常用操作

以下說明與本解決方案相關之常用操作：

#### 手動觸發監控指標採集

您可於 LibreNMS 安裝目錄**以 LibreNMS 服務身份**執行下列命令手動觸發並測試監控指標採集：

```bash
./check-services.php -d
```

## 參考資料

本產品於開發期間參考了下列資料：

* [Nagios Plugins - LibreNMS Docs](https://docs.librenms.org/Extensions/Services/)  
  說明 Nagios 外掛程式在 LibreNMS 監控系統中的使用方式。

## 銘謝

本產品仰賴[節省工具箱有限公司](https://www.jason.tools/)提供的監控程序雛型，特此致謝。

## 授權條款

除非另有註明（個別檔案的開頭 / [檔案開頭註解](https://reuse.software/spec-3.3/#comment-headers)），本產品以 [MIT 授權條款](https://opensource.org/licenses/MIT) 釋出供大眾於授權範圍內自由使用。

本作品遵從 [REUSE 規範](https://reuse.software/spec/)，參閱 [REUSE - Make licensing easy for everyone](https://reuse.software/) 網站以了解本產品的授權相關資訊。
