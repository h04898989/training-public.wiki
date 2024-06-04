# Connect Line notify with line bot
## 讓 Line Bot 發送訊息讓使用者 跟 LineNotify 綁定

```python
# 創造URL程式碼：
# 這邊的 os.environ 就是把資料從 Heroku 的設定檔那邊找到並拿下來用，不知道整麼用的可以看上一篇
# 這段程式碼主要是會回傳一串 URL 這時候就能跟我們上次的 LineBot 去做結合直接回傳回去給使用者去做綁定！

line_bot_api = "你的linebot CHANNEL_ACCESS_TOKEN"
handler = "你的linebot CHANNEL_SECRET"
callback_url = "你的linebot callback url"

import urllib
line_notify_client_id = "你的line notify client id"
line_notify_client_secret = "你的line notify client secret"
redirect_uri = callback_url
def create_auth_link(user_id, client_id=line_notify_client_id, redirect_uri=redirect_uri):

    data = {
        'response_type': 'code',
        'client_id': client_id,
        'redirect_uri': redirect_uri,
        'scope': 'notify',
        'state': user_id
    }
    query_str = urllib.parse.urlencode(data)

    return f'https://notify-bot.line.me/oauth/authorize?{query_str}'
```

## 回傳給 Line Notify 並拿取使用者 Access Token
```python
# 監聽綁定回傳跟綁定完成會發送你好的訊息程式碼
from flask import request
@app.route("/callback/notify", methods=['GET'])
def callback_notify():
    #assert request.headers['referer'] == 'https://notify-bot.line.me/'
    code = request.args.get('code')
    state = request.args.get('state')
    #print("Code:"+code)
    #print("state:"+state)
    #print(event.source.group_id)

    # Get Access-Token
    access_token = get_token(code, line_notify_client_id, line_notify_client_secret, redirect_uri)
    #print("AccessToken="+access_token)
    #print("Clinet_id"+line_notify_client_id)
    google_sheet(line_notify_client_id,access_token)
    send_message(access_token,text_message="你好")   #發訊息

    return '恭喜完成 LINE Notify 連動！請關閉此視窗。'

#拿取幫綁訂人的access_token
import json
def get_token(code, client_id=line_notify_client_id, client_secret=line_notify_client_secret, redirect_uri=redirect_uri):
    url = 'https://notify-bot.line.me/oauth/token'
    headers = { 'Content-Type': 'application/x-www-form-urlencoded' }
    data = {
        'grant_type': 'authorization_code',
        'code': code,
        'redirect_uri': redirect_uri,
        'client_id': client_id,
        'client_secret': client_secret
    }
    data = urllib.parse.urlencode(data).encode()
    req = urllib.request.Request(url, data=data, headers=headers)
    page = urllib.request.urlopen(req).read()
    res = json.loads(page.decode('utf-8'))
    #print(data)
    return res['access_token']

#利用notify發出訊息
def send_message(access_token, text_message):
    url = 'https://notify-api.line.me/api/notify'
    headers = {"Authorization": "Bearer "+ access_token}
    data = {'message': text_message}
    data = urllib.parse.urlencode(data).encode()
    req = urllib.request.Request(url, data=data, headers=headers)
    page = urllib.request.urlopen(req).read()
```

# Reference
- [Line Bot 之利用 Line Notify 突破限制吧！](https://okhand.org/post/line-bot2/)
- [串接Line Notify步驟記錄](https://hackmd.io/@leonsnoopy/rJk1hUkxE)
- [[上手 LINE Notify 不求人：一行代碼都不用寫的推播通知方法](https://blog.miniasp.com/post/2020/02/17/Go-Through-LINE-Notify-Without-Any-Code)](https://blog.miniasp.com/post/2020/02/17/Go-Through-LINE-Notify-Without-Any-Code): 如何從access_token抓到user_id或line_id
- [flask-line-notify github](https://github.com/louis70109/flask-line-notify): 尚未看

