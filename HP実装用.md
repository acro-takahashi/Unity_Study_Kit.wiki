内部カウント処理
```
    public int HP = 2;//HPの値追加
    void OnCollisionEnter(Collision obj)
    {
        if (obj.transform.name == "PlayerShot(Clone)")
        //　「""」の中はどのオブジェクトと衝突するか
        //　このソースはShotCubeという弾を打った時に生成されている「ShotCube(Clone)」で設定
        {
            Debug.Log("hit");//デバッグ用。当たったときにコンソールにhitが出ていたらここまで通ってる
            Destroy(obj.gameObject);//弾削除処理

            if (HP > 0)
            {
                HP--;
                Debug.Log(HP);
                if (HP == 0)
                {
                    //hitPointText.text = "";//拡張用
                    Destroy(Prefab);//HP0のときにPrefabに設定されているゲームオブジェクトを削除する
                }
                else
                {
                    //string str = hitPointText.text;//拡張用
                    //string str1 = str.Substring(0, str.IndexOf(":") + 1);//拡張用
                    //string str2 = HP.ToString();//拡張用
                    //hitPointText.text = str1 + str2;//拡張用
                }
            }
        }
    }
```
