# 連結google apps script到Line notify，主動推播訊息
1. 登入[LINE notify](https://notify-bot.line.me/zh_TW/)
2. 右上點選帳號下拉式選單 -> 點選"個人頁面" -> 發行存取權杖（開發人員用）(Generate access token) -> 選擇"發行權杖"(Generate token) -> 填寫"權杖名稱"(顯示在如下範例處) -> 選擇要接收的聊天室(此例選1對1) -> 點選"發行" -> 複製"權杖代碼"(只會顯示一次)
3. 安裝[Google Apps Script GitHub 助手](https://chrome.google.com/webstore/detail/google-apps-script-github/lfjcgcmkmjjlieihflfhjopckgpelofo?hl=zh-TW&utm_source=chrome-ntp-launcher)
4. 進[Google Apps Script 主頁](https://script.google.com/home)，新建立一個專案
5. 左上方更改專案名稱
6. 將 myFunction 函數名稱改為 doPost 或 doGet，如下
```
function doPost() {
    UrlFetchApp.fetch('https://notify-api.line.me/api/notify', {
        'headers': {
           'Authorization': 'Bearer ' + '你的權杖',
        },
        'method': 'post',
        'payload': {
            'message':'測試一下！'
        }
    });
}
```
7. 點選上方三角形的執行鈕
8. 因為我們的 Apps Script 會連到外部服務，所以一開始會跳出存取權限的視窗，換句話說也就是同意外部服務使用你 Google 的帳號執行這個 Apps Script，這裡點選允許就行了
9. 允許後，Line就能收到測試訊息

![image](https://github.com/h04898989/training/assets/30618021/35d84731-6027-4433-9c69-eacaab6191bf)

# Reference
[github LINE-Notify](https://github.com/capeta0507/LINE-Notify)
