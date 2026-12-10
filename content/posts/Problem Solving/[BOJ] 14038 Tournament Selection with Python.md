---
author: ["Jxun-h"]
title: "[BOJ] 14038 Tournament Selection with Python"
date: "2026-12-10 09:00:20+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "구현", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/14038" target="_blank">BOJ 14038 Tournament Selection</a>

<br>

### 💡 조건

1.  한 선수가 여섯 경기를 치르고, 무승부는 없다.

2.  입력은 여섯 줄이며 각 줄은 `W`(승) 또는 `L`(패) 다.

3.  **5승 또는 6승이면 1그룹**, **3승 또는 4승이면 2그룹**, **1승 또는 2승이면 3그룹**이다.

4.  한 번도 이기지 못하면 탈락해 **-1** 을 출력한다.

5.  **구현 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
W
L
W
W
L
W
```

#### 실행결과 1

```py
2
```

#### 예제 2

```py
L
L
L
L
L
L
```

#### 실행결과 2

```py
-1
```

<br>

### ⌨️ 문제 풀이

1.  여섯 줄을 모두 읽어 **`W` 의 개수**만 세면 된다.

    ```py
    wins = cc(arr)['W']
    ```

2.  `Counter` 는 없는 키에 0을 돌려주므로, 한 번도 이기지 못한 경우를 따로 처리하지 않아도 센다.

3.  승수에 따라 그룹을 나눈다. 탈락 조건을 가장 먼저 보고 그다음은 작은 쪽부터 확인했다.

    ```py
    if wins == 0:
        print(-1)
    elif wins <= 2:
        print(3)
    ```

4.  앞의 조건에서 0을 걸러냈기 때문에 `wins <= 2` 는 1승이나 2승만 남는다.

5.  경계값이 2와 4로 정해져 있으므로 조건을 옮겨 적을 때 등호 위치만 맞추면 된다.

<br>

### 🖥 소스 코드

```py
from sys import stdin
from collections import Counter as cc

arr = []
for x in range(6):
    arr.append(stdin.readline().rstrip())

wins = cc(arr)['W']

if wins == 0:
    print(-1)
elif wins <= 2:
    print(3)
elif 2 < wins <= 4:
    print(2)
else:
    print(1)
```

<br>

### 💾 느낀점

승수를 세고 구간을 나누는 문제라, 조건의 경계를 문제에서 한 글자씩 확인해 옮겼다.
`Counter` 로 한 번에 세면 글자가 하나뿐인 입력에서도 코드가 짧아진다.
