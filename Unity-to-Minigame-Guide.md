# Wechat login integration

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
GET https://api.weixin.qq.com/sns/jscode2session?appid=APPID&secret=SECRET&js_code=CODE&grant_type=authorization_code
```

Response sample:

```json
{
  "openid": "unique user id in minigame",
  "session_key": "used for decrypt userdata(not required)",
  "unionid": "unique user id across Android and minigame(not required)"
}
```

# Game invition

## Step 1. Share game with match info

```cs
using WeChatWASM;

private void Share()
{
    WX.ShareAppMessage(new ShareAppMessageOption() {
      title = "xxx invite you to the game",
      imageUrl = "https://mmocgame.qpic.cn/wechatgame/6ibArOkBiaWXxl95XSKw393fPqr6z175iaqGz2sffGf6ARM6oa41UvNjIpa1LzL7Tre/0",
      query = "roomid=xxx&userid=xxxx"
    });
}
```

## Step 2. Open game with match info

```cs
using LitJson;
using WeChatWASM;

WX.InitSDK((res) =>
{
    Debug.Log("WX SDK init success");
    var options = WX.GetLaunchOptionsSync();
    WX.ShowModal(
        new ShowModalOption() { content = "Access Success, Result: " + JsonMapper.ToJson(options) }
    );
});

```

Options sample:
```json
{
  "query": "launch options in object e.g. {"roomid": "xxx", "userid": "xxx"}",
  "referrerInfo": {
    "appId": "source appId of miniprogam",
    "extraData": ""
  }
}

```

