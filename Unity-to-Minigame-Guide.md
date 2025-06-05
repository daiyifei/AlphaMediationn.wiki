## Step 1. Install SDK

Unity -> Window -> Package Manager -> Add package from git URL...

``` git
https://github.com/wechat-miniprogram/minigame-tuanjie-transform-sdk.git
```

## Step 2. Get code

Unity side:

```cs
using WeChatWASM;

public class WeChatLogin : MonoBehaviour
{
    void Start()
    {
        WX.InitSDK((res) =>
        {
            Debug.Log("WX SDK init success");
            DoLogin();
        });
    }

    void DoLogin()
    {
        WX.Login(new LoginOption()
        {
            success = (res) =>
            {
                Debug.Log("Login success: " + res.code);
                SendCodeToServer(res.code);
            },
            fail = (err) =>
            {
                Debug.LogError("Login failed: " + err.errMsg);
            }
        });
    }

    void SendCodeToServer(string code)
    {
      // Send code to your server
    }
}
```

## Step 3. Get openid

Server side:

```
GET https://api.weixin.qq.com/sns/oauth2/access_token?appid=APPID&secret=SECRET&code=CODE&grant_type=authorization_code
```

Response sample:

```json
{
  "openid": "unique user id in minigame",
  "session_key": "used for decrypt userdata(not required)",
  "unionid": "unique user id across Android and minigame(not required)",
  "errcode": 0,
  "errmsg": "ok"
}
```
