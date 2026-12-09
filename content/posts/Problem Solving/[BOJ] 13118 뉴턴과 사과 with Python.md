---
author: ["Jxun-h"]
title: "[BOJ] 13118 뉴턴과 사과 with Python"
date: "2026-12-09 17:17:05+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "구현", "수학", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/13118" target="_blank">BOJ 13118 뉴턴과 사과</a>

<br>

### 💡 조건

1.  네 사람이 x축 위의 서로 다른 점 (p<sub>i</sub>, 0) 에 서 있다.

2.  사과는 점 (x, y)를 중심으로 하는 반지름 r인 원이며, 아래로 떨어져 **x축에 접하는 순간 멈춘다.**

3.  사과와 **충돌하는 사람의 번호**를 출력하고, 없으면 0을 출력한다.

4.  **구현, 수학 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
-5 -2 1 5
1 4 2
```

#### 실행결과 1

```py
3
```

<br>

### ⌨️ 문제 풀이

1.  사과는 아래로만 떨어지므로 **x좌표가 변하지 않는다.**
    그리고 x축에 접하는 순간 멈추므로 닿는 지점은 (x, 0) 한 점뿐이다.

2.  따라서 **사과의 x좌표와 같은 자리에 선 사람**만 충돌한다. 반지름 r과 높이 y는 답에 영향을 주지 않는다.

3.  네 사람의 좌표를 차례로 보며 같은 값을 찾고, 몇 번째인지를 출력한다.

    ```py
    for step in arr:
        if x == step:
            print(arr.index(step)+1)
            cnt += 1
    ```

4.  사람들의 좌표가 서로 다르다고 했으므로 `index` 로 번호를 찾아도 겹치지 않는다.

5.  한 명도 찾지 못했으면 0을 출력한다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

arr = list(map(int, stdin.readline().rstrip().split()))
x, y, r = map(int, stdin.readline().rstrip().split())
cnt = 0

for step in arr:
    if x == step:
        print(arr.index(step)+1)
        cnt += 1

if cnt == 0:
    print(0)
```

<br>

### 💾 느낀점

그림과 물리 설명이 길어 복잡해 보였지만, 사과가 수직으로만 떨어진다는 사실 하나로 비교 한 줄짜리 문제가 됐다.
문제에서 주어진 값 중 답에 쓰이지 않는 것이 무엇인지 먼저 가려내는 게 빠른 길이었다.
