[もくじに戻る](https://github.com/acro-takahashi/Unity_Study_Kit/wiki#unity%E3%82%92%E3%82%A4%E3%83%B3%E3%82%B9%E3%83%88%E3%83%BC%E3%83%AB%E3%81%97%E3%82%88%E3%81%86)  
# WebGLでのビルド方法    
〇ビルド画面開示  
※シーン切り替えを実装していない場合複数シーンを実装しても一つのシーンのみになります。  

1. ビルドしたいシーンを開示してファイル＞ビルド設定を開く（若しくはCtrl+Shift+B） 

参照画像①  
![image](https://user-images.githubusercontent.com/100058796/162613357-a38f4a57-3ab3-4634-856b-a69b9a368e35.png)

〇設定～ビルド方法  
1. シーンを追加したい場合はシーンを開く 
![image](https://user-images.githubusercontent.com/100058796/162613511-232d4ce6-7b8d-414b-bfad-2fdbe712f317.png)
2. シーン追加ボタンをクリックする  
　ビルドしたいシーンがあることを確認する  
　※チェックマークでビルドから外すことも可能  
![image](https://user-images.githubusercontent.com/100058796/162613587-43b1bf66-3b12-48ea-b22a-4a87ce37f9e0.png)
3. プラットフォームでWebGLを選択してプレイヤー設定をクリックする  
![image](https://user-images.githubusercontent.com/100058796/162613632-b28929c8-659e-40aa-bd52-44e52910c8b0.png)
4. playerタブを開示する  
![image](https://user-images.githubusercontent.com/100058796/162613678-305e1e87-6c98-4a0c-a626-b684cb9f6a96.png)
5. 公開設定タブを開き、以下を変更する  
　・圧縮形式：無効  
　　※GitHubにuploadする場合に必要な設定  
　・解答フォールバック：有  
　設定後に×で閉じる  
![image](https://user-images.githubusercontent.com/100058796/162613766-f31afe3e-1de7-4f1e-a4f5-70c40917ece5.png)
6. ビルドボタンをクリックする  
![image](https://user-images.githubusercontent.com/100058796/162613886-ffe218aa-4152-4102-bbc7-bb2b357451c5.png)
7. ファイルを保存するフォルダを選択する  
※ここではデスクトップ＞TEST＞Build_Testを指定する  
![image](https://user-images.githubusercontent.com/100058796/162614134-5deb147e-0815-4a5a-a052-b4a56fc28ccd.png)
8. 指定したフォルダにファイルが生成されている事を確認できればビルド完了  
![image](https://user-images.githubusercontent.com/100058796/162614449-77c06833-7a36-4f9c-aa3e-5066f040d75c.png)

# ビルドしたWebGLをGitHubにアップロード  
〇GitHubへのアップロード  
1. GitHubへアクセスし、「+」ボタンから「New repository」を選択する  
![image](https://user-images.githubusercontent.com/100058796/162614793-f1d9e806-7761-4a2d-a37e-d089cdd413a0.png)
2. 任意のレポジトリ名を設定し、「Create　repository」を選択する  
![image](https://user-images.githubusercontent.com/100058796/162614912-c884708e-5b63-47d7-98cb-7edcc7921ef8.png)
3. GitHub Desktopを開き、「Curent repository」＞「Add」＞「clone repositoly…」を選択する  
![image](https://user-images.githubusercontent.com/100058796/162616643-e7562cd3-3876-4f32-9c16-e403b1394383.png)
4. 作成したレポジトリを選択し、「Clone」を選択する  
![image](https://user-images.githubusercontent.com/100058796/162616401-641a7268-989b-41af-b5f7-08d97852f21e.png)
5. ローカルの「ドキュメント」＞「GitHub」に作成したレポジトリのフォルダが生成されているので、 
ビルドしたファイルをコピー＆ペーストする  
![image](https://user-images.githubusercontent.com/100058796/162616933-3cfd07f0-a771-45b0-92bd-58efe22d1c7d.png)
6. GitHub Desktopでファイルが表示されている事を確認し、  
「Summary (required)」と「Description」任意のテキストを入力し、「Commit to main」を実行する  
![image](https://user-images.githubusercontent.com/100058796/162617305-7cccea83-f188-4588-b52c-4cf70d2066d3.png)
7. コミットが完了後、WebのGitHubへ戻り、「Settings」を選択する  
![image](https://user-images.githubusercontent.com/100058796/162617554-ed903a82-fbb7-4d0b-a58f-83d336e4a573.png)
8. Settingsページ下部の「GitHub Pages」から「Check it out here！」を選択する  
![image](https://user-images.githubusercontent.com/100058796/162617639-13d7edad-4b5c-455c-8ca7-54d1c4b4c673.png)
9. GitHub Pagesへ遷移するので、「Source」を「none」から「main」へ変更し、「Save」を実行する  
![image](https://user-images.githubusercontent.com/100058796/162618102-f2b3ee40-0bde-4d9a-a72d-aa0a1107340e.png)
10. 画面上部にURLが生成される  
![image](https://user-images.githubusercontent.com/100058796/162617958-077f37e6-4744-427e-9cc5-ea441ee06f8c.png)
11. 時間経過でレポジトリ内に「Environments」の項目が追加されれば、ページへアクセス可能となる  
![image](https://user-images.githubusercontent.com/100058796/162619103-c6a14bf1-6739-4c59-8aad-115d78b6da96.png)
