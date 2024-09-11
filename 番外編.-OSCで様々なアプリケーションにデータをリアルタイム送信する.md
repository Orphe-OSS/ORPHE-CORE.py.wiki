OSC通信を利用することで様々なアプリケーションにリアルタイムデータを送信することができます。このページでは orphe_core.py を利用して取得したセンサデータをOSCで別のアプリケーションに送信するプラクティスを紹介します。なお、リポジトリにはすでに [oscHub.py](https://github.com/Orphe-OSS/ORPHE-CORE.py/blob/main/oscHub.py) というサンプルコードがあり、これを実行してざまざまなアプリケーションにデータを送信してみます。

## Unity
ここでは [extOSC](https://assetstore.unity.com/packages/tools/input-management/extosc-open-sound-control-72005) という無料のライブラリを利用してpythonからのセンサデータを取得してみます。extOSC Assetsをunityプロジェクトに追加した後、

```
pip install python-osc
python oscHub.py
```

を実行します。

次に、以下のcsharpコードをAssetsディレクトリ内に OscOrpheReceiver.cs として作成し、以下をコピーアンドペースとしてください。次にこのコードをMain Camera等の適当なgameObjectにアタッチしたらUnityを実行してください。Consoleに加速度データを観察できたら成功です。

```csharp
using UnityEngine;
using extOSC;

public class OscOrpheReceiver : MonoBehaviour
{
    // 受信ポート
    public int port = 5005;
    
    // OSCレシーバー
    private OSCReceiver receiver;

    void Start()
    {
        // OSCレシーバーの初期化
        receiver = gameObject.AddComponent<OSCReceiver>();
        receiver.LocalPort = port;

        // メッセージのマッピング
        receiver.Bind("/acc", OnReceiveMessage);
    }

    // メッセージ受信時のコールバック
    private void OnReceiveMessage(OSCMessage message)
    {
        Debug.Log("Received from Python: " + message.Values[0].FloatValue + ", " + message.Values[1].FloatValue + ", " + message.Values[2].FloatValue);
    }
}
```
<img width="1351" alt="スクリーンショット 2024-09-11 15 48 53" src="https://github.com/user-attachments/assets/ecdad178-5453-4baf-b6e2-2144dc74ec86">


## touchDesiger
CHOPオペレータから OSC In を選択し、下の画像のように設定することでそれぞれの加速度が取得できます
<img width="446" alt="スクリーンショット 2024-09-11 15 51 32" src="https://github.com/user-attachments/assets/339032c8-d95c-4f25-bcaa-d1351ec6c523">

