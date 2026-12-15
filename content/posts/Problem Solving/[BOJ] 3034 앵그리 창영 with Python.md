---
author: ["Jxun-h"]
title: "[BOJ] 3034 앵그리 창영 with Python"
date: "2026-12-15 20:30:15+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "수학", "기하학", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/3034" target="_blank">BOJ 3034 앵그리 창영</a>

<br>

### 💡 조건

1.  **A × B** 크기의 박스가 있다.

2.  성냥의 길이가 주어질 때 **박스에 들어가는지** 판정한다.

3.  들어가면 `DA`, 아니면 `NE` 를 출력한다.

4.  **수학, 기하 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
5 3 4
3
4
5
6
7
```

#### 실행결과 1

```py
DA
DA
DA
NE
NE
```

#### 예제 2

```py
2 12 17
21
20
```

#### 실행결과 2

```py
NE
DA
```

<br>

### ⌨️ 문제 풀이

1.  성냥은 가로나 세로로 놓을 수도 있고, **대각선으로 비스듬히** 놓을 수도 있다.

2.  가장 길게 넣을 수 있는 길이는 **대각선**이고, 그 값은 `√(A² + B²)` 다.

    ```py
    if a >= k or b >= k or (((a ** 2) + (b ** 2)) ** 0.5) >= k:
        print('DA')
    ```

3.  사실 대각선이 가로·세로보다 항상 길므로 **대각선만 비교해도** 된다.
    앞의 두 조건은 없어도 결과가 같다.

4.  제곱근을 쓰면 실수 비교가 되는데, 양변을 제곱해 `A² + B² >= K²` 로 비교하면
    **정수끼리** 비교할 수 있어 오차가 없다.

5.  길이가 정확히 같아도 들어가므로 `>=` 를 쓴다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

n, a, b = map(int, stdin.readline().rstrip().split())

for step in range(n):
    k = int(stdin.readline().rstrip())

    if a >= k or b >= k or (((a ** 2) + (b ** 2)) ** 0.5) >= k:
        print('DA')
    else:
        print('NE')
```

<br>

### 💾 느낀점

대각선이 가장 길다는 것만 알면 피타고라스 한 줄로 끝나는 문제였다.
실수 비교를 정수 비교로 바꾸는 방법도 같이 적어 두었는데, 범위가 커지면 꼭 필요한 처리다.
