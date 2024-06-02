# Outline
- [連結google apps script到Line notify，主動推播訊息](https://github.com/h04898989/training-public/wiki/Line%E2%80%90notify%E2%80%90with%E2%80%90google%E2%80%90apps%E2%80%90script#%E9%80%A3%E7%B5%90google-apps-script%E5%88%B0line-notify%E4%B8%BB%E5%8B%95%E6%8E%A8%E6%92%AD%E8%A8%8A%E6%81%AF)
- [Project: 定時推播低調股資訊到email](https://github.com/h04898989/training-public/wiki/Line%E2%80%90notify%E2%80%90with%E2%80%90google%E2%80%90apps%E2%80%90script#project-%E5%AE%9A%E6%99%82%E6%8E%A8%E6%92%AD%E4%BD%8E%E8%AA%BF%E8%82%A1%E8%B3%87%E8%A8%8A%E5%88%B0email)
- [Project: 定時推播低調股資訊到Line Notify](https://github.com/h04898989/training-public/wiki/Line%E2%80%90notify%E2%80%90with%E2%80%90google%E2%80%90apps%E2%80%90script#project-%E5%AE%9A%E6%99%82%E6%8E%A8%E6%92%AD%E4%BD%8E%E8%AA%BF%E8%82%A1%E8%B3%87%E8%A8%8A%E5%88%B0line-notify)
- [Reference](https://github.com/h04898989/training-public/wiki/Line%E2%80%90notify%E2%80%90with%E2%80%90google%E2%80%90apps%E2%80%90script#reference)

---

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

# Project: 定時推播低調股資訊到email

1. 登入[LINE notify](https://notify-bot.line.me/zh_TW/)
2. 右上點選帳號下拉式選單 -> 點選"個人頁面" -> 發行存取權杖（開發人員用）(Generate access token) -> 選擇"發行權杖"(Generate token) -> 填寫"權杖名稱"(顯示在如下範例處) -> 選擇要接收的聊天室(此例選1對1) -> 點選"發行" -> 複製"權杖代碼"(只會顯示一次)
3. 安裝[Google Apps Script GitHub 助手](https://chrome.google.com/webstore/detail/google-apps-script-github/lfjcgcmkmjjlieihflfhjopckgpelofo?hl=zh-TW&utm_source=chrome-ntp-launcher)
4. 進[Google Apps Script 主頁](https://script.google.com/home)，新建立一個專案
5. 左上方更改專案名稱
6. 將Reference的[PTTPotentialStockCrawler](https://github.com/adrianwu8516/PTTPotentialStockCrawler)clone到專案內

![image](https://github.com/h04898989/training/assets/30618021/d62ad297-a51c-4fd6-a6c6-011835da1092)

7. 點選上方三角形的執行鈕
8. 因為我們的 Apps Script 會連到外部服務，所以一開始會跳出存取權限的視窗，換句話說也就是同意外部服務使用你 Google 的帳號執行這個 Apps Script，這裡點選允許就行了
9. 允許後，email就能收到低調股的推播mail

![image](https://github.com/h04898989/training/assets/30618021/48b0c488-37e8-4987-92a8-212eb597b7ea)

10. 點選左側時鐘圖樣

![image](https://github.com/h04898989/training/assets/30618021/f7c90229-6bed-412d-98d5-c3cdefcf967c)

11. 點選右下方"新增觸發條件"
12. "選擇您要執行的功能"選擇要定時執行的Function(此例為pttPotentialStockParser)，"選取時間型觸發條件類型"選擇多久執行一次
13. 完成

# Project: 定時推播低調股資訊到Line Notify

參考上一個project

在pttPotentialStockCrawler.gs新增一個function doPost
```
function doPost(msg) {
  UrlFetchApp.fetch('https://notify-api.line.me/api/notify', {
      'headers': {
         'Authorization': 'Bearer ' + 's0GgSfXTaIPf7w4kdObjkMws5Fn9V7nHeiqoC30uPKr',
      },
      'method': 'post',
      'payload': {
          'message':msg
      }
  });
}
```
並做以下幾行的修改
```
      // Set Mail Content
      mailObj[postUrl] = postObj[postUrl]
      mailObj[postUrl].score = potentialScore
+      msg += postObj[postUrl]["title"]
+      msg += " "
+      msg += potentialScore
+      msg += "\n"
    }
  }
  mailer(yourMailLst, mailObj)
+  doPost(msg)
}
```

# Reference
- [github LINE-Notify](https://github.com/capeta0507/LINE-Notify)
- [PTTPotentialStockCrawler](https://github.com/adrianwu8516/PTTPotentialStockCrawler)
