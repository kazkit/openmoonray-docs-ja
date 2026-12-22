---
title: "ArrasクライアントAPI"
---

# ArrasクライアントAPI {#arras-client-api}

アプリケーションでは、Arras Client APIを使用して、MoonRayのインタラクティブレンダリングを統合することができます。Client API自体はMoonRay専用ではありません。MoonRayクライアントでMoonRay固有の部分を扱うには、mcrt_messagesおよびmcrt_dataioの追加ライブラリを使用する必要があります。クライアントコードは、MoonRayのメインレンダラライブラリにも、mcrt_computation内のMoonRay Arras計算にも直接リンクしません。これらはArrasシステムによって自動的にロードされます。 

通常、MoonRayネイティブのRDLB形式でシーン記述を生成するために、scene_rdl2ライブラリへのリンクが必要です。パフォーマンス上の理由から、MoonRayの計算処理はRDLA形式をサポートしていませんが、対応を追加することは難しくありません。また、使用するシーンオブジェクトの"プロキシ"ライブラリをロードできる必要もあります。これらのプロキシには、実際のレンダリングコードを含まず、オブジェクトのアトリビュート記述が含まれています。scene_rdl2はプロキシを使ってシーン記述を検証するため、レンダラへの送信前に、発生し得る多くのエラーをクライアント側で検出できます。

## クライアントの例 {#example-client}

簡潔にするため、通常はユーザ入力に基づいて設定する値の一部を、コード内で定数として定義しています。

```c++
const std::string COORDINATOR_URL("arras:local");
const std::string SESSION_NAME("single_render");
const unsigned NUM_MACHINES = 1;
const std::string SCENE_FILE("example.rdla");
const std::string SCENE_DELTA_FILE("example_delta.rdla");
```

Coordinator URLに"arras:local"を指定して、クライアントがArrasのローカルモードを使用するように設定しています。分散モードを使用するには、これをCoordinatorサービスのURLに変更します。それ以外のコードは変更する必要はありません。

通常、クライアントでは、シーンデータを別の形式からMoonRayネイティブのRDLBに変換してからArrasに送信する必要があります。この例では、RDLA形式のファイルからデータを読み込むだけにします。

Arras Client APIの中心となるクラスは`SDK`です。このクラスの各インスタンスは単一のセッションを表わします。同時に複数のセッションを実行する場合は、SDKオブジェクトを複数作成します。同様に、単一セッションから受信したレンダリング済みフレームをデコードするには、[`ClientReceiverFb`](../doxygen-pages/#mcrt_dataioclientreceiverfb)のインスタンスを使用します。

```c++
std::unique_ptr<mcrt_dataio::ClientReceiverFb> theFbReceiver;
std::unique_ptr<arras4::sdk::SDK> theSdk;
```

main()関数では、まずこれらのオブジェクトを初期化します。

**設定**
```c++
int main(int argc, char* argv[])
{
        theSdk.reset(new arras4::sdk::SDK);
        theSdk->setSyncSend();
        theSdk->setMessageHandler(&messageHandler);
        theSdk->setStatusHandler(&statusHandler);
        theSdk->setExceptionCallback(&exceptionCallback);
 
        theFbReceiver.reset(new mcrt_dataio::ClientReceiverFb);
    ...
```

`setSyncSend()`を呼び出すと、メッセージが送信されるまで`SDK`の`sendMessage`関数がブロックします。代わりに`setAsyncSend()`を使用すると、`sendMessage`はメッセージをバックグラウンドスレッドで送信するためのキューに追加し、すぐに戻ります。GUIアプリケーションでは、こちらのほうが適している場合があります。

`theSdk`には3つのコールバック関数を登録します。これらの実装については、後ほど説明します。

次に、新しいセッションを作成します。そのためには、次の3つが必要です。
- セッション定義
- セッションを作成するCoordinatorのURL
- セッションオプションのセット

```c++
arras4::client::SessionDefinition session_def = arras4::client::SessionDefinition::load(SESSION_NAME);
if (NUM_MACHINES > 1) {
    session_def["mcrt"]["arrayExpand"] = NUM_MACHINES;
}
std::string url(COORDINATOR_URL);
arras4::client::SessionOptions options;
```

セッション定義については[こちら]({{ "/developer-reference/arras/arras-session-definitions/" | absolute_url }})で詳しく説明しています。このコードでは、ファイルからJSONテンプレートを読み込み、mcrt計算処理の数がNUM_MACHINESと一致するように変更します。コードの先頭でNUM_MACHINESを1に設定しているため、これは効果を持ちませんが、複数のマシンでレンダリングする場合に計算処理の数をどのように設定するかを示しています。

コードの先頭でCOORDINATOR_URLに"arras:local"をハードコードしています。これにより、Coordinatorサービスに要求するのではなく、クライアントライブラリ自体がローカルマシン上にセッションを作成します。 

`SessionOptions`には、何を誰がレンダリングしているかに関する情報、つまり制作名、ショット、アセット、チームなどが含まれます。Coordinatorは、Arrasの使用状況のログ記録と監査にこの情報を使用します。この例では、すべてのフィールドを未定義のままにします。

**セッションの作成**
```c++
std::string sessionId;
try {
    sessionId = theSdk->createSession(session_def, url, options);
} catch (const arras4::sdk::SDKException& e) {
    std::cerr << e.what() << std::endl;
}
if (sessionId.empty()) {
    std::cerr << "Session creation failed" << std::endl;
    return -1;
}
```

セッションの作成に失敗すると、`createSession`は例外をスローします。失敗の最も一般的な原因は、Coordinatorがセッション定義の要求を満たすマシンを見つけられないことです。Coordinator URLが正しくない場合や、ローカルモードで複数の計算が要求された場合も、作成に失敗します。

セッションIDはUUID文字列です。クライアントコードで直接使用する必要はありませんが、セッションに関連付けられたログやトラッキング情報を探すために使用できます。

クライアントコードがセッションへの接続を確立する時点では、必要なプロセスの起動はまだ進行中であることが一般的です。最初のメッセージを送信する前に、起動が完了するまで待つ必要があります。

**作成完了を待機**
```c++
bool ready = theSdk->waitForEngineReady(30);
if (!ready) {
    std::cerr << "Session startup timed out" << std::endl;
    return -1;
}
```

`waitForEngineReady(30)`は、起動が完了するまで最大30秒間ブロックして待機します。必要に応じて、ブロックしない関数`isEngineReady()`も使用できます。適切なタイムアウト値は、ネットワークの速度や、ローカルモードと分散モードのどちらで実行しているかによって異なります。起動に失敗した場合は、通常、セッションに割り当てられたマシンの1台以上が正常に機能していません。

この例では、`scene_rdl2`ライブラリを使用してRDLAファイルからシーンを読み込みます。データを別のフォーマットから変換する場合は、通常、コードによって`scene_rdl2::rdl2::SceneContext`オブジェクトに格納します。

**レンダリングするシーンを読み込む**
```c++
scene_rdl2::rdl2::SceneContext scene;
scene.setProxyModeEnabled(true);
scene_rdl2::rdl2::readSceneFromFile(SCENE_FILE, scene);
```

セッションでレンダリングを開始するには、シーンの内容を含む`RDLMessage`を送信する必要があります。`BinaryWriter`は`SceneContext`をRDLBとしてエンコードし、メッセージに格納します。

**シーンをArrasに送信**
```c++
mcrt::RDLMessage::Ptr rdlMsg = std::make_shared<mcrt::RDLMessage>();
scene_rdl2::rdl2::BinaryWriter writer(scene);
writer.toBytes(rdlMsg->mManifest, rdlMsg->mPayload);
theSdk->sendMessage(rdlMsg);
scene.commitAllChanges();
```

`theSdk`の送信モードをSyncに設定しているため、`sendMessage`はメッセージの送信後に戻ります。セッション内のmcrt計算プロセスがメッセージを受信すると、シーンのレンダリングを開始します。最初の"レンダリング準備"期間が終わると、クライアントはレンダリング済みフレームを含むメッセージを受信し始めます。

シーンが変更された場合は、セッションに更新を送信できます。`BinaryWriter`で`setDeltaEncoding(true)`を呼び出すと、前回の`SceneContext::commitAllChanges()`以降に変更されたオブジェクトと値だけがエンコードされます。説明のため、10秒待ってから"差分"ファイルをコンテキストに読み込み、更新を送信します。

**シーンを更新して再送信**
```c++
sleep(10);

scene_rdl2::rdl2::readSceneFromFile(SCENE_DELTA_FILE, scene);
writer.setDeltaEncoding(true);
writer.toBytes(rdlMsg->mManifest, rdlMsg->mPayload);    
rdlMsg->mForceReload = false;
theSdk->sendMessage(rdlMsg);
scene.commitAllChanges();
```

`rdlMsg->mForceReload`をfalseに設定すると、mcrt計算プロセスは既存のシーンにこのメッセージを適用します。新しいシーンで最初から開始するには、`mForceReload = true`にしたメッセージを送信します。

main関数の最後の手順では、10秒待ってからセッションを終了します。実際には、ユーザが要求したとき、またはレンダリングが完了したときに終了することになります。

**セッションを終了**
```c++
sleep(10);

theSdk->shutdownSession();
if (!theSdk->waitForDisconnect(30)) {
    std::cerr << "Session failed to disconnect on request" << std::endl;
    theSdk->disconnect();
}
```

`shutdownSession()`は、セッションを正常に終了する方法です。Arrasはセッションに関する情報を含むステータスメッセージを送り返してから、クライアントとのリモート接続を切断します。シャットダウンで問題が発生した場合、通常は1つ以上の計算プロセスが応答しなくなり、正常に終了しないことが原因です。その場合、`waitForDisconnect(30)`関数は30秒後にタイムアウトします。その後、クライアントコードは`disconnect()`を呼び出し、クライアント側の接続を閉じます。
## メッセージハンドラ {#message-handler}

クライアントがメッセージを受信するたびに、バックグラウンドスレッドからメッセージハンドラ関数が呼び出されます。まずメッセージの種類を特定し、内容を取り出します。

**メッセージを受信**
```c++
void messageHandler(const arras4::api::Message& msg)
{
    if (msg.classId() == mcrt::ProgressiveFrame::ID) {
        mcrt::ProgressiveFrame::ConstPtr frameMsg = msg.contentAs<mcrt::ProgressiveFrame>();
    }
```
  
ProgressiveFrameメッセージは、シェーディングの進行に合わせて、mcrt計算プロセスとmerge計算プロセスから一定間隔で送信されます。各メッセージには前回のメッセージとの差分が含まれます。[`ClientReceiverFb`](../doxygen-pages/#mcrt_dataioclientreceiverfb)は、これらの差分を画像に累積する方法を備えています。

**デコード**
```c++
theFbReceiver->decodeProgressiveFrame(*frameMsg, true, [&]() {});
```

クレジットメッセージを使用している場合は、デコードの完了後に更新を送り返します。

**クレジット応答**
```c++
 mcrt::CreditUpdate::Ptr creditMsg = std::make_shared<mcrt::CreditUpdate>();
creditMsg->value() = 1;
theSdk->sendMessage(creditMsg);
```

[`ClientReceiverFb`](../doxygen-pages/#mcrt_dataioclientreceiverfb)は、レンダリングの進行状況を0から1までの数値で示すことができます。また、ステータス値も示します。ステータス値は`STARTED`、`RENDERING`、`FINISHED`、`CANCELLED`、または`ERROR`です。

**ステータスを表示**
```c++
std::cout << "Render progress " << theFbReceiver->getProgress();      
bool frameComplete = theFbReceiver->getStatus() == mcrt::BaseFrame::FINISHED;
```

最初のフレームを受信した後は、いつでも`theFbReceiver`から現在の画像を取得できます。この例では、フレームが完成するまで待ってから、画像をRgb888データとして取り出します。

**最終画像を処理**
```c++
if (frameComplete) {
    std::vector<float> rgbaData;
    theFbReceiver->getBeauty(rgbaData);
    deliverImage(theFbReceiver->getWidth(),
        theFbReceiver->getHeight(),
         rgbaData);
}
```
 
この例では、`deliverImage`は未定義のままです。

`ProgressiveFrame`メッセージには、ビューティー画像以外の画像が含まれる場合があります。[`ClientReceiverFb`](../doxygen-pages/#mcrt_dataioclientreceiverfb)の`getHeatMap`、`getWeightBuffer`、`getRenderOutput`を使って、これらの画像にアクセスできます。画像は *Rgb888* 形式でも利用できます。

## ステータスハンドラ {#status-handler}

クライアントがArrasからステータスメッセージを受信すると、ステータスハンドラ関数が呼び出されます。これらのメッセージは、セッションのシャットダウンやエラーによる失敗などのイベントをクライアントに通知するために使われます。クライアントでステータスハンドラを定義する必要はありませんが、定義するとユーザにエラーを報告することができます。

ステータスメッセージはJSON形式で、"execStatus"フィールドにセッションの現在のステータスが格納されています。ステータスが"stopped"の場合、"execStoppedReason"にセッションが停止した理由が格納されています。クライアントから`shutdownSession`を呼び出してセッションを終了した場合、理由は"clientShutdown"になります。クライアントから`SDK::disconnect()`を呼び出すと、Arrasがステータスメッセージを送信する前に切断されます。

```c++
void statusHandler(const std::string& status)
{
    arras4::api::Object statusObject;
    try {
        arras4::api::stringToObject(status,statusObject); 
    } catch(arras4::api::ObjectFormatError& error) {
        std::cerr << "Error parsing status message: " << error.what() << std::endl;
        return;  
    }
    
    arras4::api::ObjectConstRef execStatus = statusObject.get("execStatus",arras4::api::Object());
    if (execStatus.isString() && execStatus.asString() == "stopped") {        
        arras4::api::ObjectConstRef stopReason = statusObject.get("execStoppedReason",arras4::api::Object());
        if (stopReason.isString()) {
            if (stopReason.asString() == "clientShutdown") {
                std::cout << "Session stopped by client shutdown" << std::endl;
            } else {    
                std::cerr << "Session stopped due to " << stopReason.asString() << std::endl;
            }
        }
    }
}
```

## 例外コールバック {#exception-callback}

受信メッセージはバックグラウンドスレッドで処理されます。Asyncモードでは、送信メッセージも同様に処理されます。いずれかのスレッドで例外がスローされた場合、Arrasは任意の例外コールバックを呼び出します。例外コールバック関数を定義すると、デバッグが容易になります。

```c++
void exceptionCallback(const std::exception& e)
{
    std::cerr << "Exception: " << e.what() << std::endl;
}
```
## クライアントのコード例 {#client-example-code}

```c++
#include <mcrt_dataio/client/receiver/ClientReceiverFb.h>
#include <sdk/sdk.h>

#include <scene_rdl2/scene/rdl2/BinaryWriter.h>
#include <scene_rdl2/scene/rdl2/SceneContext.h>
#include <scene_rdl2/scene/rdl2/Utils.h>

#include <message_api/Message.h>
#include <client/api/AcapAPI.h>
#include <client/api/SessionDefinition.h>

#include <mcrt_messages/ProgressiveFrame.h>
#include <mcrt_messages/RDLMessage.h>
#include <mcrt_messages/CreditUpdate.h>

const std::string COORDINATOR_URL("arras:local");
const std::string SESSION_NAME("single_render");
const unsigned NUM_MACHINES = 1;
const std::string SCENE_FILE("example.rdla");
const std::string SCENE_DELTA_FILE("example_delta.rdla");

std::unique_ptr<mcrt_dataio::ClientReceiverFb> theFbReceiver;
std::unique_ptr<arras4::sdk::SDK> theSdk;

void deliverImage(unsigned width, unsigned height, std::vector<float>& rgbaData)
{
}

void messageHandler(const arras4::api::Message& msg)
{
    if (msg.classId() == mcrt::ProgressiveFrame::ID) {
        mcrt::ProgressiveFrame::ConstPtr frameMsg = msg.contentAs<mcrt::ProgressiveFrame>();
        theFbReceiver->decodeProgressiveFrame(*frameMsg, true, [&]() {});

        mcrt::CreditUpdate::Ptr creditMsg = std::make_shared<mcrt::CreditUpdate>();
        creditMsg->value() = 1;
        theSdk->sendMessage(creditMsg);

        std::cout << "Render progress " << theFbReceiver->getProgress();
      
        bool frameComplete = theFbReceiver->getStatus() == mcrt::BaseFrame::FINISHED;
        if (frameComplete) {
            std::vector<float> rgbaData;
            theFbReceiver->getBeauty(rgbaData);
            deliverImage(theFbReceiver->getWidth(),
                         theFbReceiver->getHeight(),
                         rgbaData);
        }
    }  
}



void statusHandler(const std::string& status)
{
    arras4::api::Object statusObject;
    try {
        arras4::api::stringToObject(status,statusObject); 
    } catch(arras4::api::ObjectFormatError& error) {
        std::cerr << "Error parsing status message: " << error.what() << std::endl;
        return;  
    }
    
    arras4::api::ObjectConstRef execStatus = statusObject.get("execStatus",arras4::api::Object());
    if (execStatus.isString() && execStatus.asString() == "stopped") {        
        arras4::api::ObjectConstRef stopReason = statusObject.get("execStoppedReason",arras4::api::Object());
        if (stopReason.isString()) {
            if (stopReason.asString() == "clientShutdown") {
                std::cout << "Session stopped by client shutdown" << std::endl;
            } else {    
                std::cerr << "Session stopped due to " << stopReason.asString() << std::endl;
            }
        }
    }
}

void exceptionCallback(const std::exception& e)
{
    std::cerr << "Exception: " << e.what() << std::endl;
}

int main(int argc, char* argv[])
{
    // Create and initialize SDK object
    theSdk.reset(new arras4::sdk::SDK);

    theSdk->setSyncSend();
    
    theSdk->setMessageHandler(&messageHandler);
    theSdk->setStatusHandler(&statusHandler);
    theSdk->setExceptionCallback(&exceptionCallback);
 
    theFbReceiver.reset(new mcrt_dataio::ClientReceiverFb);

    // Collect creation parameters 
    arras4::client::SessionDefinition session_def = arras4::client::SessionDefinition::load(SESSION_NAME);
    if (NUM_MACHINES > 1) {
        session_def["mcrt"]["arrayExpand"] = NUM_MACHINES;
    }
    std::string url(COORDINATOR_URL);
    arras4::client::SessionOptions options;

    // Try to connect
    std::string sessionId;
    try {
        sessionId = theSdk->createSession(session_def, url, options);
    } catch (const arras4::sdk::SDKException& e) {
        std::cerr << e.what() << std::endl;
    }
    if (sessionId.empty()) {
        std::cerr << "Session creation failed" << std::endl;
        return -1;
    }

    std::cout << "Session created with id " << sessionId << std::endl;

    // We have to wait until the session is ready before sending a message
    bool ready = theSdk->waitForEngineReady(30);
    if (!ready) {
        std::cerr << "Session startup timed out" << std::endl;
        return -1;
    }

    std::cout << "Session is ready" << std::endl;

    // Load a scene and send to session
    scene_rdl2::rdl2::SceneContext scene;
    scene.setProxyModeEnabled(true);
    scene_rdl2::rdl2::readSceneFromFile(SCENE_FILE, scene);

    mcrt::RDLMessage::Ptr rdlMsg = std::make_shared<mcrt::RDLMessage>();
    scene_rdl2::rdl2::BinaryWriter writer(scene);
    writer.toBytes(rdlMsg->mManifest, rdlMsg->mPayload);
    theSdk->sendMessage(rdlMsg);
    scene.commitAllChanges();

    std::cout << "Sent initial scene" << std::endl;
    sleep(10);

    // Load a delta and send
    scene_rdl2::rdl2::readSceneFromFile(SCENE_DELTA_FILE, scene);
    writer.setDeltaEncoding(true);
    writer.toBytes(rdlMsg->mManifest, rdlMsg->mPayload);    
    rdlMsg->mForceReload = false;

    theSdk->sendMessage(rdlMsg);
    scene.commitAllChanges();

    std::cout << "Sent scene delta" << std::endl;
    sleep(10);

    theSdk->shutdownSession();
    if (!theSdk->waitForDisconnect(30)) {
        std::cerr << "Session failed to disconnect on request" << std::endl;
        theSdk->disconnect();
    }

    std::cout << "Session disconnected" << std::endl;
    return 0;
}
```
## クライアント構成の代替案 {#alternative-client-configurations}

クライアントからcomputationsに一部の処理を移すことができます。既存のMoonRay computationsを拡張するか、新しいものをセッションに追加します。たとえば、別のシーン形式からRDLBに変換するcomputationを作成してdispatchノードの前に配置したり、ProgressiveFrame形式から通常の画像形式や動画形式に変換するcomputationを追加したりできます。これを行なう理由はいくつかあります。computationsとシーンデータの両方がクラウドにある場合、クラウドとクライアント間のデータ転送を最小限に抑えたいことがあります。シーンデータをクライアントに読み込む代わりに、シーンを構築するための小さな"レシピ"を送信できます。このレシピは、クラウドで実行されるcomputationによって評価され、RDLBシーンが生成されます。たとえば、C++拡張機能を作成せずにクライアントをウェブブラウザ内で実行したい場合は、レンダリング結果を標準的な画像に変換するcomputationを追加できます。もちろん、この方法ではセッションからクライアントへのデータ帯域幅が大幅に増加する可能性があり、レンダリング画像が比較的小さいか圧縮されていない限り、実用的ではないでしょう。


