# プレイヤーの動きを解析する

AccessiVR ではプレイヤーの動きを解析する際に、下記のステップが必要になります。

1. [解析を行うための Script を実装](#unity-%E3%81%AB%E3%81%A6%E3%83%97%E3%83%AC%E3%82%A4%E3%83%A4%E3%83%BC%E3%81%AE%E5%8B%95%E3%81%8D%E3%82%92%E8%A7%A3%E6%9E%90%E3%81%99%E3%82%8B%E3%81%9F%E3%82%81%E3%81%AE-script-%E3%82%92%E5%9F%8B%E3%82%81%E8%BE%BC%E3%82%80)
1. 実際にアプリを実行してデータを蓄積
1. [管理画面から日付を選択しデータセットを作成](#%E7%AE%A1%E7%90%86%E7%94%BB%E9%9D%A2%E3%81%A7%E3%83%87%E3%83%BC%E3%82%BF%E3%81%AE%E9%9B%86%E8%A8%88%E3%82%92%E3%81%99%E3%82%8B)(※1)
1. [Unity Editorから作成したデータセットのデータをダウンロードして、データの解析を行う](#unity-editor-%E3%81%AB%E3%81%A6%E3%83%97%E3%83%AC%E3%82%A4%E3%83%A4%E3%83%BC%E3%81%AE%E5%8B%95%E3%81%8D%E3%82%92%E8%A7%A3%E6%9E%90%E3%81%99%E3%82%8B)

※1 データの集計には多少の時間がかかります。

## Unity にてプレイヤーの動きを解析するための Script を埋め込む

### プレイヤーIDを発行する

集計する際にはユニークなIDが必要なので `CreatePlayerId()` を使用して、ユニークなIDを生成します。  
その他のAPIでも使用します。

```cs
string playerId = AccessiVRCore.Instance.CreatePlayerId();
```

### トラッキングの開始

トラッキングの開始時には先程生成した `PlayerId` とともに、集計用のユニークなID(SectionIdと呼称しています)を指定します。   
※ SectionIdは任意の文字列を指定することができますが、同一アプリケーション内で重複したIDを指定してしまうと集計結果がおかしくなってしまうのでご注意下さい。

```cs
AccessiVRCore.Instance.StartPlayerCapture(string playerId, string sectionId, (out string type, out Vector3 position, out Vector3 direction) =>
{
  // SteamVR の場合
  var steamVrCamera = FindObjectOfType<SteamVR_Camera>();

  // VRDevice の model 
  type = VRDevice.model;

  // HMD の position を指定
  position = steamVrCamera.transform.position;

  // HMD の 向きを指定
  direction = steamVrCamera.transform.rotation * Vector3.forward;
});
```

### トラッキングの終了

トラッキングの終了時には開始時に指定したパラメーターと同じ値を指定します。

```cs
AccessiVRCore.Instance.StopPlayerCapture(string playerId, string sectionId);
```

### トラッキング中のイベントを発行する

トラッキング中にはイベントを発行することができます。  
このイベントはどのプレイヤーがどのタイミングでイベントを発行したのかが解析できます。

`eventId` は任意の文字列を指定することができます。 
`x, y, z`の引数はイベントがどこで発生したかを記録できます。

```cs
AccessiVRCore.Instance.PlayerEvent(string playerId, string sectionId, string eventId, float x, float y, float z);
```

## 管理画面でデータの集計をする

Unityから送信したデータを解析するために管理画面から抽出条件を追加します。  

管理画面の `ユーザー行動解析` メニューから下記の画面に移動します。

<a href="./images/playercapture/front_extraction_list.png"><img src="./images/playercapture/front_extraction_list.png" width="200"></a>

`抽出条件を追加` ボタンから新規に条件を指定します。

<a href="./images/playercapture/front_extraction_add.png"><img src="./images/playercapture/front_extraction_add.png" width="200"></a>

Unityにて記述した `sectionId` を記述して、データを抽出する期間を指定します。

データの抽出には多少の時間がかかるので、処理中のタグがあるうちは解析データを見ることはできません。

## Unity Editorにてプレイヤーの動きを解析する

### 解析データのダウンロード

`Window -> AccessiVR -> AccessiVR` を選択すると下記のような Window が出現します。

<a href="./images/playercapture/unityeditor_datamanager_empty.png"><img src="./images/playercapture/unityeditor_datamanager_empty.png" width="200"></a> 

先程、データを抽出したデータセットをダウンロードするために、`Extraction List`タブに移動してAccessiVRにログインします。

<a href="./images/playercapture/unityeditor_extractionlist_initial.png"><img src="./images/playercapture/unityeditor_extractionlist_initial.png" width="200"></a>

ログイン後、データセットを作成したアプリケーションのIDを指定し、データセットの一覧を取得します。

<a href="./images/playercapture/unityeditor_extractionlist_application_id.png"><img src="./images/playercapture/unityeditor_extractionlist_application_id.png" width="200"></a>

データセットの一覧が表示されるので、解析したいデータの`Download`ボタンをクリックしてデータをダウンロードをします。  
同時に複数のデータをダウンロードすることも可能です(順番にダウンロードされます)。

ダウンロードが完了すると、`Completed`の表示に変るので、`Data Manager`タブに移動します。

※ 一度ダウンロードしたデータは削除しない限り、ログインせずとも解析を行うことができます。

### PlayerTimelineを解析する

PlayerTimelineを解析するために、DataManagerに表示されているダウンロード済みのデータ一覧の解析したいデータの`PlayerTimeline`ボタンを押します。  

<a href="./images/playercapture/unityeditor_datamanager_list.png"><img src="./images/playercapture/unityeditor_datamanager_list.png" width="200"></a>

データを開くのに少々時間がかかりますが、読み込みが終ると下記のような Window が表示されます。

<a href="./images/playercapture/unityeditor_playertimeline.png"><img src="./images/playercapture/unityeditor_playertimeline.png" width="400"></a>

PlayerTimelineの表示とともに、Scene Viewのほうには下記のような描画が追加されます。

<a href="./images/playercapture/unityeditor_playercapture.png"><img src="./images/playercapture/unityeditor_playercapture.png" width="400"></a>

球がプレイヤー,円錐がプレイヤーの視線方向を表します。

#### PlayerTimelineのUI説明

<a href="./images/playercapture/unityeditor_playertimeline_ui.png"><img src="./images/playercapture/unityeditor_playertimeline_ui.png" width="600"></a>

- ![#ff0000](https://placehold.it/15/ff0000/000000?text=+) 再生ボタンです。Timelineの再生/停止が可能
- ![#ff7f00](https://placehold.it/15/ff7f00/000000?text=+) 表示/非表示の切り替えボタン
- ![#ffff00](https://placehold.it/15/ffff00/000000?text=+) ソロボタンです。チェックがついているプレイヤーだけを表示します
- ![#7fff00](https://placehold.it/15/7fff00/000000?text=+) プレイヤーバーです。データがその時間まで存在していることを示しています。
- ![#00fffe](https://placehold.it/15/00fffe/000000?text=+) イベントです。発行したイベントを表しています。
- ![#007fff](https://placehold.it/15/007fff/000000?text=+) タイムルーラーです。ドラッグすることで任意の時間にシークできます。
- ![#0000ff](https://placehold.it/15/0000ff/000000?text=+) 現在表示されているタイムラインの時間(秒数)です。

### SectionSummaryを解析する

SectionSummaryを解析するにはDataManagerの左下のチェックボックスにチェックした後、SceneViewの左下に表示されるPopupViewから表示したいデータIDを選択することで表示することができます。

<a href="./images/playercapture/unityeditor_sectionsummary.png"><img src="./images/playercapture/unityeditor_sectionsummary.png" width="500"></a>