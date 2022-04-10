[もくじに戻る](https://github.com/acro-takahashi/Unity_Study_Kit/wiki#unity%E3%82%92%E3%82%A4%E3%83%B3%E3%82%B9%E3%83%88%E3%83%BC%E3%83%AB%E3%81%97%E3%82%88%E3%81%86)  

# 「SAColliderBuilder」で「Japanese Otaku City」にコライダー（当たり判定）を付けよう

※**事前準備**  
「[Japanese Otaku Cityを用いて街グラフィックの配置](https://github.com/acro-takahashi/Unity_Study_Kit/wiki/Japanese-Otaku-City%E3%82%92%E7%94%A8%E3%81%84%E3%81%A6%E8%A1%97%E3%82%B0%E3%83%A9%E3%83%95%E3%82%A3%E3%83%83%E3%82%AF%E3%81%AE%E9%85%8D%E7%BD%AE)」が完了している状態とします。  


# 「SAColliderBuilder」の  Assetsを追加しよう  

1. プロジェクトを起動後、エディタ上部のメニューの[ウィンドウ]から、[アセットストア]を選ぶ

<img src="https://user-images.githubusercontent.com/100058298/160266990-4d8f6019-eac0-4196-8630-dee1cfc2f290.png" width="75%">
  
2. エディタ上にアセットストアのウィンドウを表示させ[Search online]からアセットストアへ遷移する  
※アセットストアにログインできていない場合は、開いているブラウザよりUnityのアカウントでログイン  
<img src="https://user-images.githubusercontent.com/100058298/160266997-54134a28-2269-430c-b4f2-b645b86675b5.png" width="70%">


3. Asset Storeの上部検索欄から、「SAColliderBuilder」を検索する  
  
4. 検索結果から「SAColliderBuilder」を選択する  

<img src="https://user-images.githubusercontent.com/87881133/162613686-e304a0ce-7705-42f1-ba7b-458924ae2c74.png" width="70%">

5. 「SAColliderBuilder」のページから「Add to My Assets」を選択する  

<img src="https://user-images.githubusercontent.com/87881133/162613767-09c512e7-7c70-4265-a64d-9c23f8fc8540.png" width="50%">

6. 利用規約が表示されるので「Accept」を選択する  

<img src="https://user-images.githubusercontent.com/100058796/160277406-f5659bb2-41b5-40be-a2f7-f386824db384.png" width="50%">

7. アセットの追加が完了したら「Open in Unity」を選択する  

![](https://user-images.githubusercontent.com/100058796/160278780-08d7cf4e-8bb9-42fd-8495-82b568b26cbc.png)

8. パッケージマネージャーが表示されるのでアセット追加した「SAColliderBuilder」を選択し右下から「インポート」を選択する  
<img src="https://user-images.githubusercontent.com/87881133/162613864-4f28d214-b778-40ab-bb76-321cb6ed0884.png" width="75%">

9. すべて選択したまま「インポート」を選択します。  
<img src="https://user-images.githubusercontent.com/87881133/162613893-7d0e1fd1-396d-4f64-bcbf-e2070bfe2ad3.png" width="50%">  
10. 「PQ_Remake_AKIHABARA」のプレハブをすべて展開します  
  
[展開の必要性の説明はこちら](https://github.com/acro-takahashi/Unity_Study_Kit/wiki/%E3%82%AD%E3%83%A3%E3%83%A9%E3%82%AF%E3%82%BF%E3%83%BC%E5%8B%95%E4%BD%9C%E3%81%A8%E3%82%AB%E3%83%A1%E3%83%A9%E5%8B%95%E4%BD%9C%E3%82%92%E9%80%A3%E6%90%BA%E3%81%95%E3%81%9B%E3%82%8B#:~:text=%E3%83%97%E3%83%AC%E3%83%8F%E3%83%96%E5%8C%96%E3%81%97%E3%81%A6%E3%81%84%E3%82%8B%E7%8A%B6%E6%85%8B%E3%81%A0%E3%81%A8%E8%A6%AA%E3%82%AA%E3%83%96%E3%82%B8%E3%82%A7%E3%82%AF%E3%83%88%E3%81%A7%E3%81%82%E3%81%A3%E3%81%A6%E3%82%82%E3%80%81%E5%88%A5%E3%81%AE%E3%82%AA%E3%83%96%E3%82%B8%E3%82%A7%E3%82%AF%E3%83%88%E3%82%92%E5%AD%90%E3%81%AB%E5%85%A5%E3%82%8C%E3%82%8B%E3%81%93%E3%81%A8%E3%81%8C%E5%87%BA%E6%9D%A5%E3%81%AA%E3%81%84%E3%81%9F%E3%82%81%E3%80%81%E5%B1%95%E9%96%8B%E3%81%97%E3%81%BE%E3%81%99%E3%80%82)  

![](https://user-images.githubusercontent.com/87881133/162614082-475dd2cf-a64c-4529-b08c-b918b3e7a861.png)  
11. ヒエラルキーの「PQ_Remake_AKIHABARA」に「Assets/SAColliderBuilder/Scripts/SAMeshColliderBuilder.cs」をドラッグ＆ドロップする
<img src="https://user-images.githubusercontent.com/87881133/162615743-8a849682-bd1b-4195-b000-aaa973150db9.png" width="50%">  
12. 手順11で「PQ_Remake_AKIHABARA」のインスペクターに追加したスクリプトでProcessを選択する  
※しばらくコライダー生成でPCが重たくなります。
![](https://user-images.githubusercontent.com/87881133/162615822-bd91e628-124e-4f59-9d08-41f8ff80d736.png)  
成功時は以下の様にシーン内の「PQ_Remake_AKIHABARA」オブジェクトに緑色の線（コライダーライン）が表示されます。  
<img src="https://user-images.githubusercontent.com/87881133/162615937-c7e4b0f7-4dbe-4f6b-80f2-d9687c3cd43c.png" width="75%">  
以上で街の当たり判定（コライダー）が完成となります。  
※しっかりとした実装ではありませんがアセットストアの無料アイテムで実装するには十分なクオリティとなります。  

当たり判定実装前の動作  
|  当たり判定実装前  |  当たり判定実装後  |
| ---- | ---- |
|  ![Videotogif (6)](https://user-images.githubusercontent.com/87881133/162616392-e2a5a2e3-f47e-46b2-a069-c28ab61de35b.gif)  |  ![Videotogif (5)](https://user-images.githubusercontent.com/87881133/162616335-ff51cf8c-4dd2-4bf0-a58c-accaf74b67a5.gif)  |

