---
author: ["Jxun-h"]
title: "[BOJ] 11312 삼각 무늬 - 2 with Python"
date: "2026-12-15 19:11:20+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "수학", "기하학", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/11312" target="_blank">BOJ 11312 삼각 무늬 - 2</a>

<br>

### 💡 조건

1.  한 변이 **A**인 정삼각형을 한 변이 **B**인 정삼각형으로 완전히 덮는다.

2.  A는 B로 나누어떨어진다.

3.  필요한 작은 정삼각형의 **최소 개수**를 출력한다.

4.  **수학, 기하 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
2
2 1
3 3
```

#### 실행결과 1

```py
4
1
```

<br>

### ⌨️ 문제 풀이

1.  큰 삼각형의 한 변을 B로 나누면 **k = A / B** 줄이 나온다.

2.  각 줄에 들어가는 작은 삼각형의 개수는 **1, 3, 5, ...** 로 홀수씩 늘어난다.
    위쪽 줄은 하나, 그 아래는 세 개(정방향 2개, 역방향 1개) 하는 식이다.

    ```py
    g = 3
    result = 1
    for x in range(1, a // b):
        result += g
        g += 2
    ```

3.  홀수를 k개 더하면 **k²** 이므로, 답은 `(A / B)²` 이다. 반복 없이 바로 구할 수 있다.

4.  넓이로 생각해도 같다. 닮음비가 k이면 넓이비는 k²다.

5.  A가 B로 나누어떨어진다는 조건이 있어 딱 맞게 덮인다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

for step in range(int(stdin.readline().rstrip())):
    a, b = map(int, stdin.readline().rstrip().split())
    g = 3
    result = 1

    for x in range(1, a // b):
        result += g
        g += 2

    print(result)
```

<br>

### 💾 느낀점

홀수를 더해 가는 과정이 결국 제곱이라는 것을 알고 나면 한 줄로 줄어드는 문제였다.
넓이비로 접근하면 더 빨리 보이는데, 줄마다 세어 보면서 규칙을 확인하는 것도 나쁘지 않았다.
