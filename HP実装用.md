ソースのみ記載しますので、どういった処理となるか、  
どうやると実装可能なのかをいろいろ試してみてください！  


以下が参考用のチケットとなります。  
https://github.com/acro-takahashi/SapporoFPS/issues/11  
https://github.com/acro-takahashi/SapporoFPS/issues/12  
https://github.com/acro-takahashi/SapporoFPS/issues/28  

```
using Invector.vCharacterController;
using System.Collections;
using System.Collections.Generic;
using UnityEngine;

public class PlayerHit : MonoBehaviour
{

    [Header("HP0のときに削除するキャラを入れる。つまりこのスクリプト入れたプレハブ")]
    public GameObject Prefab;
    public  int HP = 2;//HPの初期値を保存する

    void OnCollisionEnter(Collision obj)
    {
        if (obj.transform.name == "EnemyShot(Clone)")
        //　「""」の中はどのオブジェクトと衝突するか
        {
            Debug.Log("HIT");//デバッグ用、ここまででIFに入っていることがわかる
            Destroy(obj.gameObject);//弾削除

            if (HP > 0)
            {
                HP--;
                //Debug.Log(HP);
                if (HP == 0)
                {

                    Debug.Log("操作OFF後");
                    Destroy(playerPrefab);

                }
            }
        }
    }
}
```
