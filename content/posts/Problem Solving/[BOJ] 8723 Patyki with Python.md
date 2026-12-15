---
author: ["Jxun-h"]
title: "[BOJ] 8723 Patyki with Python"
date: "2026-12-15 21:00:30+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "수학", "기하학", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/8723" target="_blank">BOJ 8723 Patyki</a>

<br>

### 💡 조건

1.  막대 **세 개**의 길이가 주어진다.

2.  **직각삼각형**을 만들 수 있으면 1, **정삼각형**이면 2, 둘 다 아니면 0을 출력한다.

3.  막대는 자를 수 없고 전부 써야 한다.

4.  **수학, 기하 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
3 4 5
```

#### 실행결과 1

```py
1
```

<br>

### ⌨️ 문제 풀이

1.  **정렬**해 두면 가장 긴 변이 맨 뒤로 온다.

2.  직각삼각형은 피타고라스 정리로 확인한다.

    ```py
    if (arr[2] ** 2) == (arr[0]**2 + arr[1] ** 2):
        print(1)
    ```

3.  정삼각형은 세 변이 모두 같은 경우다.

4.  두 조건은 **동시에 성립할 수 없다.** 정삼각형은 직각삼각형이 될 수 없기 때문이다.
    그래서 순서는 상관없다.

5.  제곱한 채로 비교하므로 오차가 없다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

arr = sorted(list(map(int, stdin.readline().rstrip().split())))

if (arr[2] ** 2) == (arr[0]**2 + arr[1] ** 2):
    print(1)

elif arr[0] == arr[1] == arr[2]:
    print(2)

else:
    print(0)
```

<br>

### 💾 느낀점

직각삼각형과 정삼각형은 같이 성립할 수 없어서 분기 순서를 고민하지 않아도 됐다.
정렬로 빗변을 고정하는 처리는 이 묶음에서만 세 번째라, 이제는 반사적으로 쓰게 된다.
