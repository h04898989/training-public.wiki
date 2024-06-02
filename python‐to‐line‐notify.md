# Outline
- [outline](https://github.com/h04898989/training-public/wiki/python%E2%80%90to%E2%80%90line%E2%80%90notify#outline)
- [basic line notify](https://github.com/h04898989/training-public/wiki/python%E2%80%90to%E2%80%90line%E2%80%90notify#basic-line-notify)
- [img url message line notify](https://github.com/h04898989/training-public/wiki/python%E2%80%90to%E2%80%90line%E2%80%90notify#img-url-message-line-notify)
- [Reference](https://github.com/h04898989/training-public/wiki/python%E2%80%90to%E2%80%90line%E2%80%90notify#reference)

---

# basic line notify
```python
#基本功能測試
import requests

def lineNotifyMessage(token, msg):
    headers = {
        "Authorization": "Bearer " + token, 
        "Content-Type" : "application/x-www-form-urlencoded"
    }

    payload = {'message': msg }
    r = requests.post("https://notify-api.line.me/api/notify", headers = headers, params = payload)
    return r.status_code


if __name__ == "__main__":
  token = '你的權杖內容'
  message = '基本功能測試'
  lineNotifyMessage(token, message)
```

# img url message line notify
```python
#分享鐵人幫
import requests
from bs4 import BeautifulSoup as bs 

def lineNotifyMessage(token, msg, img):

    headers = {
        "Authorization": "Bearer " + token, 
        "Content-Type" : "application/x-www-form-urlencoded"
    }

    payload = {
        'message': msg,
        'imageThumbnail' : img, #imageThumbnail、imageFullsize為成對的圖片，各有尺寸大小
        'imageFullsize' : img,
        'stickerPackageId' : 2, #stickerPackageId、stickerId為貼圖成對的編號，參閱Line Sticker List
        'stickerId' : 520
    }
    r = requests.post("https://notify-api.line.me/api/notify", headers = headers, params = payload)
    return r.status_code



if __name__ == "__main__":
  token = '記得更換為您的權杖'
  message = '大賢者【告】今日網友梗圖Top1'
  url = 'https://memes.tw/wtf' # 爬取https://memes.tw/wtf中網友創作的第一張梗圖
  img = bs(requests.get(url).text ,"lxml").find_all("", {'class': 'img-fluid'})[0]['data-src']
  
  lineNotifyMessage(token, message, img)
```
# Reference
[Day 8 : LINE Notify 訊息推播通知 (Python版)](https://ithelp.ithome.com.tw/articles/10234115)
[實作01.用 Python 傳送 LINE 訊息.ipynb](https://colab.research.google.com/drive/1hOl0TMJaxphDJF6Z3KlbMKw-8Qkw9zyq?authuser=0&pli=1)
