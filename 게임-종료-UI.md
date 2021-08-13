게임 종료 UI
=============   
01. UI에서 Text를 생성합니다.
![image](https://user-images.githubusercontent.com/86348187/129423235-4a1a1c3a-50b3-45b9-897b-eefd09eb3661.png)   

02. Text를 게임 종료라고 적용하고 크기와 위치를 설정합니다.
![image](https://user-images.githubusercontent.com/86348187/129423413-58760282-b760-44ea-acd7-37078c140af0.png)   

03. GameManager GameObject를 생성합니다.   
![image](https://user-images.githubusercontent.com/86348187/129424146-3ab31387-fb60-41cc-b9d8-c68f385d6666.png)   

04. GameManger 스크립트를 생성하고 GameManager GameObject에 부착합니다.
![image](https://user-images.githubusercontent.com/86348187/129424439-2546759b-a7f6-493b-a5a3-d7748c57a695.png)   

05. 아래와 같이 코드를 작성합니다.
```

using System.Collections;
using System.Collections.Generic;
using UnityEngine;
using UnityEngine.UI;
using UnityEngine.SceneManagement;

public class GameManager : MonoBehaviour
{
    public Text text;

    private void Start() {
        text.gameObject.SetActive(false);
    }

    public void GameOver()
    {
        text.gameObject.SetActive(true);
        Time.timeScale = 0;
    }

    private void Update() {
        if(Input.GetKeyDown(KeyCode.R))
        {
            Time.timeScale = 1;
            SceneManager.LoadScene("Main");
        }
    }
}


```

06. Canavs에 Text를 GameManger에 연결합니다.
![image](https://user-images.githubusercontent.com/86348187/129424586-d983c65d-84b8-4cb8-a4a8-c28550260031.png)   

06. 접근 제한자란?   
 접근 제한자란 외부로부터 접근할 수 있는 범위를 제한할 때 사용하는 문법입니다.   
<https://www.csharpstudy.com/CSharp/CSharp-access-modifier.aspx>   

07. GameObject.Find()란?   
 Scene내에 배치되어 있는 오브젝트를 찾을 때 사용하는 함수 입니다.   
<https://docs.unity3d.com/ScriptReference/GameObject.Find.html>   

08. GetComponent<>()란?
 게임오브젝트가 가지고 있는 컴포넌트에 접근할 때 사용하는 함수 입니다.   
<https://docs.unity3d.com/ScriptReference/GameObject.GetComponent.html>   

09. 아래와 같이 코드를 작성하면 GameManger 오브젝트를 찾아 GamManager.cs에 접근하여 GameOver()함수를 실행합니다.   
```

using System.Collections;
using System.Collections.Generic;
using UnityEngine;

public class BoomObj : MonoBehaviour
{
    public GameObject boomVFX;
    private void OnTriggerEnter(Collider other) {
        if(other.CompareTag("PlayerShip"))
        {
            Debug.Log("플레이어가 출돌 했습니다!");
            Destroy(other.gameObject);

            Instantiate(boomVFX, gameObject.transform.position, Quaternion.identity);

            GameObject gameManagerObj = GameObject.Find("GameManager");
            gameManagerObj.GetComponent<GameManager>().GameOver();
        }
        else if(other.CompareTag("PlayerBolt"))
        {
            Debug.Log("플레이어의 총알이 충돌 했습니다!");

            Destroy(gameObject);
            Instantiate(boomVFX, gameObject.transform.position, Quaternion.identity);
        }
    }
}


```