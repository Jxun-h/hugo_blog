---
author: ["Jxun-h"]
title: "[BOJ] 9375 패션왕 신해빈 with Python"
date: "2026-12-15 21:05:20+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "수학", "조합론", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/9375" target="_blank">BOJ 9375 패션왕 신해빈</a>

<br>

### 💡 조건

1.  의상마다 **이름과 종류**가 주어진다. 같은 종류는 **하나만** 입을 수 있다.

2.  **알몸이 아닌** 조합의 수를 구한다.

3.  의상 수는 30 이하다.

4.  **수학, 조합론 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
2
3
hat headgear
sunglasses eyewear
turban headgear
3
mask face
sunglasses face
makeup face
```

#### 실행결과 1

```py
5
3
```

<br>

### ⌨️ 문제 풀이

1.  종류별로 **입지 않는 경우**까지 포함하면 선택지가 `개수 + 1` 가지다.

2.  종류가 서로 독립이므로 모두 곱한다.
    마지막에 **아무것도 입지 않은 경우 하나**를 빼면 된다.

    ```py
    temp = 1
    for i in cloth.values():
        temp *= (i + 1)
    temp -= 1
    ```

3.  종류별 개수는 딕셔너리로 셌다. 이름은 쓰이지 않는다.

4.  제출한 코드는 종류가 하나뿐인 경우를 따로 처리했는데,
    일반식에 넣어도 `(개수+1) - 1 = 개수` 로 **같은 값**이 나온다. 없어도 되는 분기다.

5.  의상이 0개면 조합이 없으므로 0을 출력한다.

<br>

### 🖥 소스 코드

```py
from sys import stdin


for _ in range(int(stdin.readline())):
    cloth = {}
    n = int(stdin.readline())
    if n == 0:
        print(0)
    else:
        for __ in range(n):
            data = list(stdin.readline().rstrip().split())

            if data[1] not in cloth:
                cloth[data[1]] = 1
            else:
                cloth[data[1]] += 1

        if len(cloth) == 1:
            print(list(cloth.values())[0])
        else:
            temp = 1
            for i in cloth.values():
                temp *= (i + 1)
            temp -= 1
            print(temp)
```

<br>

### 💾 느낀점

"입지 않는 경우"를 선택지에 포함시키는 발상이 이 문제의 핵심이었다.
따로 둔 분기가 사실 일반식과 같은 값을 준다는 것도 확인해 보고 알았다.
