Unityで以下の内容を実装することが出来る学習です。  
以前札幌9月入社生で作成していたリポジトリを基に学習用にします。  
[制作リポジトリ元](https://github.com/acro-takahashi/SapporoFPS/issues?q=is%3Aissue+is%3Aclosed)  
# もくじ
1. [Unityインストール](https://github.com/acro-takahashi/Unity_Study_Kit/wiki#unity%E3%82%92%E3%82%A4%E3%83%B3%E3%82%B9%E3%83%88%E3%83%BC%E3%83%AB%E3%81%97%E3%82%88%E3%81%86)（完成）
2. [Standard Assetsを用いてキャラ操作](https://github.com/acro-takahashi/Unity_Study_Kit/wiki/Standard-Assets%E3%82%92%E7%94%A8%E3%81%84%E3%81%A6%E3%82%AD%E3%83%A3%E3%83%A9%E6%93%8D%E4%BD%9C#:~:text=Settings-,Standard%20Assets%E3%82%92%E7%94%A8%E3%81%84%E3%81%A6%E3%82%AD%E3%83%A3%E3%83%A9%E6%93%8D%E4%BD%9C,-Edit)（完成）
3. [UnityChanを用いてキャラ操作](https://github.com/acro-takahashi/Unity_Study_Kit/wiki/UnityChan%E3%82%92%E7%94%A8%E3%81%84%E3%81%A6%E3%82%AD%E3%83%A3%E3%83%A9%E6%93%8D%E4%BD%9C)（完成）
1. [キャラクター動作とカメラ動作を連携させる](https://github.com/acro-takahashi/Unity_Study_Kit/wiki/%E3%82%AD%E3%83%A3%E3%83%A9%E3%82%AF%E3%82%BF%E3%83%BC%E5%8B%95%E4%BD%9C%E3%81%A8%E3%82%AB%E3%83%A1%E3%83%A9%E5%8B%95%E4%BD%9C%E3%82%92%E9%80%A3%E6%90%BA%E3%81%95%E3%81%9B%E3%82%8B)（完成）
1. [キャンパス指定方法](https://github.com/acro-takahashi/Unity_Study_Kit/wiki/%E3%82%AD%E3%83%A3%E3%83%B3%E3%83%91%E3%82%B9%E6%8C%87%E5%AE%9A%E6%96%B9%E6%B3%95)（完成）
4. [WebGLのビルド～アップロードまで](https://github.com/acro-takahashi/Unity_Study_Kit/wiki/WebGL%E3%81%AE%E3%83%93%E3%83%AB%E3%83%89%EF%BD%9E%E3%82%A2%E3%83%83%E3%83%97%E3%83%AD%E3%83%BC%E3%83%89%E3%81%BE%E3%81%A7)（完成）
5. [Japanese Otaku Cityを用いて街グラフィックの配置](https://github.com/acro-takahashi/Unity_Study_Kit/wiki/Japanese-Otaku-City%E3%82%92%E7%94%A8%E3%81%84%E3%81%A6%E8%A1%97%E3%82%B0%E3%83%A9%E3%83%95%E3%82%A3%E3%83%83%E3%82%AF%E3%81%AE%E9%85%8D%E7%BD%AE)（完成）
6. [SAColliderBuilderを用いて街グラフィックの当たり判定実装](https://github.com/acro-takahashi/Unity_Study_Kit/wiki/SAColliderBuilder%E3%82%92%E7%94%A8%E3%81%84%E3%81%A6%E8%A1%97%E3%82%B0%E3%83%A9%E3%83%95%E3%82%A3%E3%83%83%E3%82%AF%E3%81%AE%E5%BD%93%E3%81%9F%E3%82%8A%E5%88%A4%E5%AE%9A%E5%AE%9F%E8%A3%85)（完成）
6. [時間経過でエネミーの移動の実装【ソース作成】](https://github.com/acro-takahashi/Unity_Study_Kit/wiki/%E6%99%82%E9%96%93%E7%B5%8C%E9%81%8E%E3%81%A7%E3%82%A8%E3%83%8D%E3%83%9F%E3%83%BC%E3%81%AE%E7%A7%BB%E5%8B%95%E3%81%AE%E5%AE%9F%E8%A3%85%E3%80%90%E3%82%BD%E3%83%BC%E3%82%B9%E4%BD%9C%E6%88%90%E3%80%91)（完成）
7. [弾を前に射出する動作の実装【ソース作成】](https://github.com/acro-takahashi/Unity_Study_Kit/wiki/%E5%BC%BE%E3%82%92%E5%89%8D%E3%81%AB%E5%B0%84%E5%87%BA%E3%81%99%E3%82%8B%E5%8B%95%E4%BD%9C%E3%81%AE%E5%AE%9F%E8%A3%85%E3%80%90%E3%82%BD%E3%83%BC%E3%82%B9%E4%BD%9C%E6%88%90%E3%80%91)（完成）
8. [HPの実装【ソース作成】](https://github.com/acro-takahashi/Unity_Study_Kit/wiki/HP%E5%AE%9F%E8%A3%85%E7%94%A8)（12と同スクリプトで作成）  
9. [死亡判定の実装【ソース作成】](https://github.com/acro-takahashi/Unity_Study_Kit/wiki/HP%E5%AE%9F%E8%A3%85%E7%94%A8)（11と同スクリプトで作成）  
10. [オブジェクトをトリガーに特定座標に移動【ソース作成】](https://github.com/acro-takahashi/Unity_Study_Kit/wiki/%E3%83%AF%E3%83%BC%E3%83%97%E3%81%AE%E4%BD%9C%E3%82%8A%E6%96%B9)（完成）


# Unityをインストールしよう
[もくじに戻る](https://github.com/acro-takahashi/Unity_Study_Kit/wiki#unity%E3%82%92%E3%82%A4%E3%83%B3%E3%82%B9%E3%83%88%E3%83%BC%E3%83%AB%E3%81%97%E3%82%88%E3%81%86)  
Unityをインストールするための手順となります。  
※[https://id.unity.com/en/conversations/4f7ece7d-4b04-4859-b80a-66916af3494500ff](https://id.unity.com/en/conversations/4f7ece7d-4b04-4859-b80a-66916af3494500ff)　でアカウントを作成すること
1. [https://unity3d.com/jp/get-unity/download](https://unity3d.com/jp/get-unity/download)にアクセスする
2. 「Unity Hub をダウンロード」を選択  
![UnityDL1](https://user-images.githubusercontent.com/91651462/159203315-beda5100-78a7-41b2-8fce-40f670a210e6.jpg)
3. インストーラーに沿ってインストールする  
4. Unity Hubを起動する  
※日本語化する場合はUnity HubとUnityプロジェクト内では別々にする必要があります。  
　Unity Hubの日本語化の方法を以下図に沿って実施（プロジェクト内は後に実施します）  
![UnityDL1](https://user-images.githubusercontent.com/91651462/159204292-8fbb83da-404d-43a8-b706-c52d6309e494.jpg)  
5. Unityをインストールする（推奨リリースのバージョンのほうがネット上にあるソースに適応している可能性が高いです)  
![06](https://user-images.githubusercontent.com/91651462/159204383-4329ef58-458f-4153-9406-dcd2724ace83.jpg)  
![UnityDL1](https://user-images.githubusercontent.com/91651462/159204808-036b87e0-039d-45e2-922c-e8dd1ecd068d.jpg)  
※LTSはLong Time Support（長期サポート）の略  
以下は赤枠は推奨、その他必要な場合にチェックをつける（後程追加も可能なため、ミスしても特段問題なし）
![UnityDL1](https://user-images.githubusercontent.com/91651462/159205218-25889b1e-4266-4f55-ba1f-c7077b5509e0.jpg)  

6. **DLが完了するまで待つ**  
7. Unityアカウントでログインする  
![UnityDL1](https://user-images.githubusercontent.com/91651462/159212914-87ed51da-abbe-4d84-8c03-4a660a9ce8ba.jpg)  
8. 歯車＞ライセンス管理で「新規ライセンスの認証」から任意のものを選択する  
![UnityDL1](https://user-images.githubusercontent.com/91651462/159213142-277f87e0-ae97-4a67-b721-07ac75b21339.jpg)  
  
これで環境設定の「←」から戻り、プロジェクトから新規プロジェクト作成が可能になります。  
[もくじに戻る](https://github.com/acro-takahashi/Unity_Study_Kit/wiki#unity%E3%82%92%E3%82%A4%E3%83%B3%E3%82%B9%E3%83%88%E3%83%BC%E3%83%AB%E3%81%97%E3%82%88%E3%81%86)  
