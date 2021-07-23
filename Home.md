스페이스 슈터 게임 만들기
=======================
목차
---
1. 프로젝트 다운로드 받기
2. 프로젝트 정리
3. C# 기초
4. 게임 씬 만들기
5. 플레이어 움직이기
6. 돌덩이 만들고 움직이기
7. 충돌 처리 하기
----------------
# 프로젝트 다운로드 받기   
1. Url <https://github.com/eungyukm/UnitySpaceShooter> 을 클릭 합니다.   

2. Chapter 1을 클릭 합니다.   
![image](https://user-images.githubusercontent.com/86348187/126795253-ecef01e2-5154-44bd-8974-c24dfc6dffd0.png)

3. Download Zip을 클릭합니다.   
![image](https://user-images.githubusercontent.com/86348187/126795509-fedb3903-55a3-45fb-9e07-54cff901d240.png)

4. 다운로드한 Zip 파일을 압축을 풀고 Unity Hub를 통해 실행 시킵니다.   
-----------------------------------------------------------------
# 프로젝트 정리
1. SpaceShooter 라는 파일을 만들어 기존에 있는 모든 파일을 정리합니다.   
![image](https://user-images.githubusercontent.com/86348187/126796305-6c1a7a87-14cf-4090-9f4c-074559993dc6.png)

2. Scenes 폴더를 생성하고 Scene을 생성합니다. (Create > Scene)   
![image](https://user-images.githubusercontent.com/86348187/126796850-47d75db8-3037-4b1e-a768-ac1938371af1.png)   

3. Scene의 이름을 Main 이라고 정하고 저장합니다.
![image](https://user-images.githubusercontent.com/86348187/126798461-d3acd4ef-9fb8-41ad-88e3-5ecc18c96258.png)

3. 스크립트를 만듭니다. (Create > C# scripts)   
![image](https://user-images.githubusercontent.com/86348187/126796618-99a0a4a1-6d91-46fd-9656-74076622f9f7.png)

4. 스크립트의 이름을 DebugTest 라고 저장합니다.   
![image](https://user-images.githubusercontent.com/86348187/126801288-c74757af-9fb1-4f84-a6fd-52dc3a67f526.png)

5. GameObject를 생성합니다. (Create Empty)
![image](https://user-images.githubusercontent.com/86348187/126801481-f6a74308-9cdb-44c2-ba0f-0782c4180cd4.png)

6. GameObject의 이름을 DebugTestObj라고 변경 합니다.
![image](https://user-images.githubusercontent.com/86348187/126801968-efe617dc-a5c2-4584-9d3f-d733070b3040.png)

7. Add Component를 통해 DebugTestObj를 추가합니다.   
![image](https://user-images.githubusercontent.com/86348187/126802216-41755f78-0990-4344-bb11-362536df558d.png)   

8. DebugTest 스크립트를 실행 합니다.   
---------------------------------------------------------------------------------------------------------------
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

# 

# 과제
1. GitHub 가입하기
https://redcow77.tistory.com/240#:~:text=1.%20GitHub%20%EC%82%AC%EC%9D%B4%ED%8A%B8%EC%97%90%20%EC%A0%91%EA%B7%BC,%EB%B2%84%ED%8A%BC%EC%9D%84%20%ED%81%B4%EB%A6%AD%ED%95%98%EB%A9%B4%20%EB%90%A9%EB%8B%88%EB%8B%A4.

2. Github Desktop 설치하기
https://desktop.github.com/

