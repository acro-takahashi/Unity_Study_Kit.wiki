[もくじに戻る](https://github.com/acro-takahashi/Unity_Study_Kit/wiki#unity%E3%82%92%E3%82%A4%E3%83%B3%E3%82%B9%E3%83%88%E3%83%BC%E3%83%AB%E3%81%97%E3%82%88%E3%81%86)  
Asset Store(アセットストア)より「Standard Assets」を追加して、
キャラを配置、操作してみよう    

## ①新規プロジェクトを作成します
1. Unity　Hubを起動する  
1. サイドバーの「プロジェクト」を選択し、「新しいプロジェクト」をクリックする  
<img src="https://user-images.githubusercontent.com/100058796/160267090-c2448578-f1bd-48df-a9a9-10904247e5e8.png" width="70%">

3. テンプレート一覧の中から「3D　コア」を選択する  
<img src="https://user-images.githubusercontent.com/100058298/160277604-2e95a390-7fc0-44cf-8406-39e0e14a9cb8.png" width="70%">

4. 「保存場所」欄のフォルダアイコンをクリックし、プロジェクトを保存する任意の箇所を指定する  

<img src="https://user-images.githubusercontent.com/100058298/160276781-24f5b0d2-85e8-4067-9bf8-a2d009d04f5d.png" width="25%">
<img src="https://user-images.githubusercontent.com/100058298/160277501-c4d0c399-c9d3-4394-8ff1-39f9eab4e4a6.png" width="75%">

5.  任意の「プロジェクト名」を設定する  

<img src="https://user-images.githubusercontent.com/100058298/160277483-64a9c4ad-4082-4a6c-85e3-bb7a7d3dcadf.png" width="40%">

6. 「プロジェクト作成」をクリックする  
<img src="https://user-images.githubusercontent.com/100058298/160277627-7c387352-7575-43e8-94d9-96db305ba603.png" width="75%">

7. しばらく待機するとプロジェクトが立ち上がる

<img src="https://user-images.githubusercontent.com/100058796/160267510-51ade151-af97-4142-94a4-0207915eceb1.png" width="75%">

## ②Asset Storeへの遷移方法

【Asset Storeとは】  
Asset Store（アセットストア）は、Unityで扱えるアセット（素材）を販売するWeb上のストアサイトです。  
1部は無料で提供されているので、初めは無料アセットを使用して操作してみましょう。  
Unityエディタ上部のメニューの[ウィンドウ]から、[アセットストア]を選びます。  
<img src="https://user-images.githubusercontent.com/100058298/160266990-4d8f6019-eac0-4196-8630-dee1cfc2f290.png">
エディタ上にアセットストアのウィンドウを表示させ[Search online]からアセットストアへ遷移します。  
※アセットストアにログインできていない場合は、開いているブラウザよりUnityのアカウントでログインをしてください。  
![](https://user-images.githubusercontent.com/100058298/160266997-54134a28-2269-430c-b4f2-b645b86675b5.png)

## ③Asset Storeから、「Standard Assets」の検索
上部検索欄より「Standard Assets」と入力します。  
![](https://user-images.githubusercontent.com/100058298/160267039-4697efe1-40d6-4739-a5a9-8f9bf787ef16.png)  
検索結果の「Standard Assets」を選択します。  
![](https://user-images.githubusercontent.com/100058298/160267048-4211f55b-a5ee-41ad-9460-3930ab978925.png)
「Standard Assets」のページから「Add to My Assets」を選択します。  
![](https://user-images.githubusercontent.com/100058298/160267266-b228491b-534d-4d2f-a34c-ef41bb645ed1.png)
利用規約が表示されるので「Accept」を選択します。  
|![](https://user-images.githubusercontent.com/100058298/160267929-138ea4cc-6f5a-4321-b34e-88aa58c69945.png)|
|:-:|

アセットの追加が完了したら「Open in Unity」を選択します。  
![](https://user-images.githubusercontent.com/100058298/160267979-5166cfc9-061f-44fd-90a0-b6f7f74aff90.png)
パッケージマネージャーが表示されるので、  
アセット追加した「Standard Assets」を選択し右下から「インポート」を選択します。  
![](https://user-images.githubusercontent.com/100058298/160267935-e9bf67f3-dc87-452d-a57c-ac0b01168095.png)

パッケージ内にはアセットがたくさん保存されており、選択してインポートできますが、  
ここでは全てインポートしたい為、すべてにチェックを入れている状態で「インポート」を選択します。  
![](https://user-images.githubusercontent.com/100058298/160267940-89919356-8909-4dec-bd20-cff5a2f9fb6b.png)
インポートには少し時間がかかるので待ちます。  
![](https://user-images.githubusercontent.com/100058298/160267943-2303cbfa-c8fe-41eb-ab1e-334c3d64c11c.png)

## ④Standard Assetsのエラーを取り除く
インポート後にそのまま「Standard Assets」のアセットを動作させようとするとエラーが発生します。  
コードを書き換えれば改修されるので、その手順を説明します。

【SimpleActivatorMenu.csを修正する】  
プロジェクトタブ内のAssets>Standard Assets>Utility>SimpleActivatorMenuをダブルクリックし、  
「Visual Studio」を開いてコードを下記のように修正します。  
1. 「using UnityEngine.UI;」を追加する  
2. 「public GUIText camSwitchButton;」から「public Text camSwitchButton;」に変更する  
![](https://user-images.githubusercontent.com/100058298/160269429-3c992510-863d-456d-a30f-52de931d5fd5.png)
![](https://user-images.githubusercontent.com/100058298/160269432-700af99d-551e-408d-95d9-bc8351f7e6db.png)
7
## ⑤キャラクターを配置する為の地面を配置しよう
キャラクターを設置してもキャラクターが動くための地面が無いと、  
重力がある為キャラクターが落下してしまいます。  
Unityエディタ上部のメニューの[ゲームオブジェクト]の[3Dオブジェクト]から[平面]を選びます。  
![](https://user-images.githubusercontent.com/100058298/160271821-f0691808-b1b5-42c1-8b2f-b1c20477b119.png)
![](https://user-images.githubusercontent.com/100058298/160271886-8d0c25a4-6952-4e50-b214-c5ca2d552901.png)

## ⑥キャラクターを配置しよう
プロジェクトタブ内のAssetsから「Standard Assets」を選択し、  
Characters>ThirdPersonCharacter>Models>Ethanをドラッグ＆ドロップで左上の「SampleScene」に配置します。  
![](https://user-images.githubusercontent.com/100058298/160273400-0fcdd5fd-be7c-4d1d-bd80-0373a6c35e49.png)

このままではキャラクターは平面の上に配置されていなく、  
重力で落ちていくので、キャラクターを平面上に配置させます。  
![](https://user-images.githubusercontent.com/100058298/160273475-4ee8b871-6b00-4105-b478-dfb97efcfafe.png)  

## ⑦キャラクターを動かしてみよう
Unityの上部の再生ボタンより、動作させます。  
キーボードの方向キーで移動、スペースでジャンプができます。  
![](https://user-images.githubusercontent.com/100058298/160275212-eb439337-3320-42da-b90f-b475a1462c08.gif)  
  
[もくじに戻る](https://github.com/acro-takahashi/Unity_Study_Kit/wiki#unity%E3%82%92%E3%82%A4%E3%83%B3%E3%82%B9%E3%83%88%E3%83%BC%E3%83%AB%E3%81%97%E3%82%88%E3%81%86)  