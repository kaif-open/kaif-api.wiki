# kaif OAuth2 授權步驟

OAuth2 是標準的 API 授權的協定，如果你不熟悉 OAuth，建議你先讀一下[Yu-Cheng Chuang的 OAuth2 簡介](http://blog.yorkxin.org/posts/2013/09/30/oauth2-1-introduction)。kaif 實作的 OAuth2 與規格有點不大一樣，原規格上的 *建議* 欄位，在 kaif 的實作裡都是 *必填* 欄位。

在開始進行前，請開發者先到 [開發者應用程式](https://kaif.io/developer/client-app) 先註冊一個應用程式。每個註冊的應用程式都有一對 `client_id` 和 `client_secret`，請勿洩露 `client_secret` 值給別人。

在申請應用程式時，有一個欄位是 `callback_uri`，這個是用來驗證隨後流程中的 `redirect_uri` 的值，簡單來說就是 `redirect_uri` 的前半段必須與 callback_uri 相同。更詳細的規則請見 [callback_uri 與 redirect_uri 驗證規則][2]


### Access token 取得步驟

目前 kaif 僅支援透過授權狀的方式取得 access token。授權狀流程適用於 mobile app，以及網頁應用程式 (需要 server，純 js 不行)。取得 access token 之後，就可以開始呼叫 API。

#### 1. 先將用戶導向 kaif 授權網頁

```
GET https://kaif.io/oauth/authorize
```

參數說明：

| 參數名           | 型別           | 說明
| --------------- | ------------- | --------------
| `client_id`     | string        | 必填，請查詢你註冊的應用程式裡的值
| `response_type` | string        | 必填，值只能是 `code`
| `scope`         | string        | 必填，授權範圍都是小寫，以空白隔開，請見 [scope 授權範圍說明][1]
| `state`         | string        | 必填，一個亂數產生的字串，再授權完後會原封不動傳回給應用程式。應用程式必須比對 `state` 值是否完全一樣
| `redirect_uri`  | string        | 必填，授權完後，kaif 會導回這個網址，此網址的開頭必須與 `callback_uri` 一致

> 注意: kaif 授權網頁需要新版的瀏覽器才能正常運作，官方建議不要使用 mobile 的 webview 來開啟授權網頁，因為大部份的 webview 功能都殘缺不全，尤其是 android。

下面是一個範例，假設 redirect_uri 是 `https://example.com/callback` 並且要求所有的授權範圍：

```
https://kaif.io/oauth/authorize?client_id=b2cabbaedc6a45ae&scope=user%20feed%20public%20article%20debate%20vote&response_type=code&state=abcdefhijklm&redirect_uri=https%3A%2F%2Fexample.com%2Fcallback
```

#### 2. kaif 導回你的 redirect_uri 網址

如果用戶同意授權給你，kaif 會導回你剛才傳過來的 `redirect_uri`，並且附上二個參數：

| 參數名           | 型別           | 說明
| --------------- | ------------- | --------------
| `code`          | string        | 授權狀，稍後你可以用此 code 交換 access token
| `state`         | string        | 第一步你傳過來的 state 值，你必須驗證該值是否與你傳出的一樣，如果不一樣表示被攻擊，你要中斷授權的流程

kaif 傳回的 `code` 可能很長，請不要截斷。另外，授權狀的有效期間很短，請收到後馬上交換 access token，不然很快就不能換了。

#### 3. 使用 code 交換 access token

最後一步是你要在你應用程式的背景打一個 POST 到 kaif 交換 access token:

```
POST https://kaif.io/oauth/access-token
```

參數說明：

| 參數名           | 型別           | 說明
| --------------- | ------------- | --------------
| `client_id`     | string        | 必填，請查詢你註冊的應用程式裡的值
| `client_secret` | string        | 必填，請查詢你註冊的應用程式裡的值
| `code`          | string        | 必填，請填上一步取得的授權狀
| `redirect_uri`  | string        | 必填，這是你第一步驟傳的值，再重新傳一次，要一模一樣
| `grant_type`    | string        | 必填，其值只能是 `authorization_code`

下面是一個完整的範列：

```
curl -XPOST 'https://kaif.io/oauth/access-token' \
     -d 'client_id=b2cabbaedc6a45ae' \
     -d 'client_secret=2a9a02e3501b4504b15b31158ed70ef0' \
     -d 'redirect_uri=https%3A%2F%2Fexample.com%2Fcallback' \
     -d 'grant_type=authorization_code' \
     -d 'code=AstdFjPc5p2l2z87..............RZo'
```

如果一切正常，你會收到一個 json 結果：

```
{
  "token_type": "Bearer"
  "access_token": ".......",
  "scope": ".....",
}
```

其中 `access_token` 就是最重要的結果，你的 app 要將此值安全的保存，之後呼叫 kaif API 時都會用到。而 `scope` 則是空白隔開的授權範圍值，這個可能與你第一步傳的不一樣 (kaif server 會做一些判斷與清理)，你的應用程式應以此回傳值為準。

### 使用 access token 呼叫 kaif API

取得 access token 後，在 http header 加上 `Authorization: Bear ...` 便可呼叫 kaif API，下面為一個 POST 到 `/v1/echo/message` 的範例：


```
# POST 一個 json
curl -H 'Authorization: Bearer 請填收到的access_token' \
     -H 'Content-Type: application/json;charset=UTF-8' \
     -XPOST 'https://kaif.io/v1/echo/message' \
     -d '{"message":"Hello world!"}'

# 回傳的結果也是 json:
{
  "data": "Hello world!"
}
```

你可以在 [kaif Open API 文件](https://kaif.io/swagger-ui.html) 查詢所有可運用的 API。 

### scope 授權範圍說明

kaif 目前的 API 授權範圍分為六個大項，如下：

| scope 名        | 說明
| --------------- | --------------
| `public`        | 取得 kaif 網頁上公開的資料，例如熱門文章、討論等等
| `feed`          | 取得用戶個人的新消息
| `article`       | 發文的權限
| `vote`          | 投票的權限
| `user`          | 取得用戶個人資料
| `debate`        | 參與討論的權限

注意 kaif 的所有 API 都需要一個授權範圍，即使該資料是公開的。所以不管如何，第一步授權時，你最少要填一個 scope，例如 `public`。如果要全部的範圍就是 `public feed article vote user debate` 這個字串。

### callback_uri 與 redirect_uri 驗證規則

在你建立的應用程式中，有個欄位 `callback_uri` 必須填寫，它是用來驗證在授權過程中的 `redirect_uri`。驗證規則很簡單：

* `callback_uri` 不能包含 kaif 這個單字
* 在授權過程中，兩個步驟都需傳 `redirect_uri` 這個參數，這兩次傳送的值都要一樣
* `redirect_uri` 的開頭必須與 `callback_uri` 相同

比方說你的 `callback_uri` 填為： `https://myapp.com/callback`，那麼你的 `redirect_uri` 可以是

| redirect_uri    | 可行嗎？
| --------------- | --------------
| `https://myapp.com/callback`        | 可以
| `https://myapp.com/callback/`        | 可以
| `https://myapp.com/callback/foo`        | 可以
| `http://myapp.com/callback`        | 不行 (不是 https)
| `https://myapp.com/foo`        | 不行 (結尾不同)

上面是網站的例子，如果是 mobile app (android or iOS)，你的 scheme 可能不是 http(s)，像是下面的組合也可以：

| callback_uri              | redirect_uri                   
| ------------------------ | --------------------------------
| `oauthkf://kf-reader`    | `oauthkf://kf-reader/xyz`
| `myapp://abcd/def`       | `myapp://abcd/def/`


[1]: #scope-授權範圍說明
[2]: #callback_uri-與-redirect_uri-驗證規則