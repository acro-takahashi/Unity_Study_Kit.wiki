[もくじに戻る](https://github.com/acro-takahashi/Unity_Study_Kit/wiki#unity%E3%82%92%E3%82%A4%E3%83%B3%E3%82%B9%E3%83%88%E3%83%BC%E3%83%AB%E3%81%97%E3%82%88%E3%81%86)    
# 新規プロジェクトを作成しよう

1. Unity Hubを起動する

2. サイドバーの「プロジェクト」を選択し、「新しいプロジェクト」をクリックする

<img src="https://user-images.githubusercontent.com/100058796/160267090-c2448578-f1bd-48df-a9a9-10904247e5e8.png" width="70%">


3. テンプレート一覧の中から「3D　コア」を選択する

<img src="https://user-images.githubusercontent.com/100058796/160277749-58a35d6a-a225-4d79-acb4-6068034922de.png" width="70%">

4. 「保存場所」欄のフォルダアイコンをクリックし、プロジェクトを保存する任意の箇所を指定する  
　※ここでは「Unity-chan test」フォルダとする  
<img src="https://user-images.githubusercontent.com/100058796/160277552-15ef4fed-e54c-45ae-b60d-09996935489e.png" width="70%">

5. 任意の「プロジェクト名」を設定する  
　※ここでは「Unity-chan」とする  
<img src="https://user-images.githubusercontent.com/100058796/160277804-50e3e82a-262b-486a-9c85-ba55b1d3fd11.png" width="40%">

6. 「プロジェクト作成」をクリックする

<img src="https://user-images.githubusercontent.com/100058796/160277907-ad7bd69b-31ce-46b9-998f-f5ddfa504bc6.png" width="75%">

7. しばらく待機するとプロジェクトが立ち上がる

<img src="https://user-images.githubusercontent.com/100058796/160267510-51ade151-af97-4142-94a4-0207915eceb1.png" width="75%">

# 「 UnityChan」の  Assetsを追加しよう  

1. プロジェクトを起動後、エディタ上部のメニューの[ウィンドウ]から、[アセットストア]を選ぶ

**【Asset Storeとは】**  
Asset Store（アセットストア）は、Unityで扱えるアセット（素材）を販売するWeb上のストアサイトです。  
1部は無料で提供されているので、初めは無料アセットを使用して操作してみましょう。  
<img src="https://user-images.githubusercontent.com/100058298/160266990-4d8f6019-eac0-4196-8630-dee1cfc2f290.png" width="75%">
  
2. エディタ上にアセットストアのウィンドウを表示させ[Search online]からアセットストアへ遷移する  
※アセットストアにログインできていない場合は、開いているブラウザよりUnityのアカウントでログイン  
<img src="https://user-images.githubusercontent.com/100058298/160266997-54134a28-2269-430c-b4f2-b645b86675b5.png" width="70%">


3. Asset Storeの上部検索欄から、「Unity-chan」を検索する  
  
4. 検索結果から「Unity Chan Model」を選択する  

<img src="https://user-images.githubusercontent.com/100058796/160278571-6284048f-10cf-456f-8ac8-3b8f17fc9638.png" width="70%">

5. 「Unity Chan Model」のページから「Add to My Assets」を選択する  

<img src="https://user-images.githubusercontent.com/100058796/160277310-64024b5e-df13-41f0-abf2-5a9d58b6f9e0.png" width="50%">

6. 利用規約が表示されるので「Accept」を選択する  

<img src="https://user-images.githubusercontent.com/100058796/160277406-f5659bb2-41b5-40be-a2f7-f386824db384.png" width="50%">

7. アセットの追加が完了したら「Open in Unity」を選択する  

![](https://user-images.githubusercontent.com/100058796/160278780-08d7cf4e-8bb9-42fd-8495-82b568b26cbc.png)

8. パッケージマネージャーが表示されるのでアセット追加した「Unity Chan Model」を選択し右下から「インポート」を選択する  
<img src="https://user-images.githubusercontent.com/100058796/160278951-276308ba-a6f7-491d-aa29-aeb49311e806.png" width="50%">

9. パッケージ内にはアセットがたくさん保存されており、選択してインポートできますが、  
ここでは全てインポートしたい為、すべてにチェックを入れている状態で、「インポート」を選択します。  
<img src="https://user-images.githubusercontent.com/100058796/160279131-b327911c-232b-4eda-a309-57838c36ee25.png" width="50%">

インポートには少し時間がかかります  
![](https://user-images.githubusercontent.com/100058298/160267943-2303cbfa-c8fe-41eb-ab1e-334c3d64c11c.png)

10. 「プロジェクト」ウィンドウ＞「Assets」フォルダ内に「unity-chan!」が表示されていれば、インポート完了
<img src="https://user-images.githubusercontent.com/100058796/160279394-4ca78472-3abd-4429-a30f-0b2d4eb96102.png" width="50%">


# キャラクターを配置する為の地面を配置しよう

キャラクターを設置してもキャラクターが動くための地面が無いと重力がある為キャラクターが落下してしまいます。  
  
1. Unityエディタ上部のメニューの[ゲームオブジェクト]の[3Dオブジェクト]から[平面]を選ぶ  
![](https://user-images.githubusercontent.com/100058298/160271821-f0691808-b1b5-42c1-8b2f-b1c20477b119.png)
![](https://user-images.githubusercontent.com/100058298/160271886-8d0c25a4-6952-4e50-b214-c5ca2d552901.png)

# キャラクターを配置しよう
1. プロジェクトタブ内のAssetsから「unity-chan!」を選択し、  
「Unity-chan! Model」＞「Prefabs」＞「for Locomotion」＞「unitychan_dynamic_locomotion」をドラッグ＆ドロップで「ヒエラルキー」に追加する

<img src="https://user-images.githubusercontent.com/100058796/160280834-8e7b36bc-3b72-4537-8954-44ede0bb41f4.png" width="70%">

キャラクターが平面の上に配置されていない場合、重力で落ちていくので、  
移動ツールやインスペクターを用いて、キャラクターを平面上に配置させます。
<img src="https://user-images.githubusercontent.com/100058796/160280555-131e664f-9b8b-48e7-9fcf-e26706b8bb5d.png" width="70%">

# キャラクターを動かしてみよう
Unityの上部の再生ボタンより、動作を開始し、  
キーボードの方向キーで移動、スペースでジャンプができます。  

![](https://user-images.githubusercontent.com/100058796/160281107-7d9c4b72-d69d-4e9f-89be-63bb407f7b96.gif)

# 画面上のメニューを非表示にする

UnityChanのAssetsはデフォルト設定の場合、  
画面右上、及び左端にメニューが表示された状態となっている為、非表示にする為に下記の操作を行います。  
![](https://user-images.githubusercontent.com/100058796/160281420-a2307284-55bd-4870-a4f3-d90a5dd21c21.png)

**【画面右上のメニューを非表示にする】**  
1. 「 Assets」＞「unity-chan!」＞「Unity-chan! Model」＞「Scripts」から、  
「UnityChanControlScriptWithRgidBody」をダブルクリックで開く  
<img src="https://user-images.githubusercontent.com/100058796/160281552-e6ade818-259d-496d-a569-323f043062f6.png" width="70%">

2. Classの下方にある「OnGui()」メソッドを全てコメントアウトする  
<img src="https://user-images.githubusercontent.com/100058796/160281731-55d5c937-608e-4f59-aa1d-290f8427a7b1.png" width="70%">

**【画面左端のメニューを非表示にする】**  
1. 「unity-chan!」＞「Unity-chan! Model」＞「Prefabs」＞「for Locomotion」＞「unitychan_dynamic_locomotion」を選択し、  
インスペクターから「Face Update」コンポーネントのチェックを外す  
<img src="https://user-images.githubusercontent.com/100058796/160282194-85eb682e-74e9-40ff-8d6b-99b40e59bae1.png" width="70%">  

[もくじに戻る](https://github.com/acro-takahashi/Unity_Study_Kit/wiki#unity%E3%82%92%E3%82%A4%E3%83%B3%E3%82%B9%E3%83%88%E3%83%BC%E3%83%AB%E3%81%97%E3%82%88%E3%81%86)  