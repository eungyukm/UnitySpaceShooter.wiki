# C# 기초
1. 변수란?   
<https://velog.io/@mgm-dev/1.-%EB%B3%80%EC%88%98%EB%9E%80-%EB%AC%B4%EC%97%87%EC%9D%B8%EA%B0%80>   

2. 변수 타입   
<https://blog.naver.com/cksk0018/221326627310>

2. 변수 덧셈 뺄쌤 하기   
```

using System.Collections;
using System.Collections.Generic;
using UnityEngine;

public class DebugTest : MonoBehaviour
{
    // Start is called before the first frame update
    void Start()
    {
        int a = 1;
        int b = 2;
        int c = 0;

        c = a + b;
        Debug.Log("결과 값 : " + c);
    }

    // Update is called once per frame
    void Update()
    {
        
    }
}

```   
3. 결과 이미지   
![image](https://user-images.githubusercontent.com/86348187/126803320-cd7b1e94-c9f1-4dda-8cb8-b7960ed81b38.png)   

4. 문자열이란?   
<https://ehpub.co.kr/c-3-4-string/>   

5. 문자열 사용해 보기   
```

using System.Collections;
using System.Collections.Generic;
using UnityEngine;

public class DebugTest : MonoBehaviour
{
    // Start is called before the first frame update
    void Start()
    {
        int a = 1;
        int b = 2;
        int c = 0;

        c = a + b;
        Debug.Log("결과 값 : " + c);

        string name = "김은규";
        Debug.Log("이름 출력 : " + name);
    }

    // Update is called once per frame
    void Update()
    {
        
    }
}

```

6. 문자열 출력 결과값   
![image](https://user-images.githubusercontent.com/86348187/126805259-6a0509bd-7555-472a-94e3-dcd974e476f4.png)   

7. 조건문이란?   
<https://blog.hexabrain.net/130>

8. 조건문 사용해 보기   
```

using System.Collections;
using System.Collections.Generic;
using UnityEngine;

public class DebugTest : MonoBehaviour
{
    // Start is called before the first frame update
    void Start()
    {
        int a = 1;
        int b = 2;
        int c = 0;

        c = a + b;
        Debug.Log("결과 값 : " + c);

        string name = "김은규";
        Debug.Log("이름 출력 : " + name);

        int x = 3;
        int y = 7;
        if(x > y)
        {
            Debug.Log("x는 y보다 큽니다.");
        }
        else
        {
            Debug.Log("y는 x보다 큽니다.");
        }
    }

    // Update is called once per frame
    void Update()
    {
        
    }
}

```

9. 결과 값   
![image](https://user-images.githubusercontent.com/86348187/126806660-e33f923f-719b-46db-8b83-5e36dff77a36.png)   
----------------------------------------------------------------------------------------------------------------   