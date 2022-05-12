内部カウント処理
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
