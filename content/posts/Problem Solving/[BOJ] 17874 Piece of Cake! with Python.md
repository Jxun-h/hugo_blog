---
author: ["Jxun-h"]
title: "[BOJ] 17874 Piece of Cake! with Python"
date: "2026-12-15 20:04:15+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "수학", "기하학", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/17874" target="_blank">BOJ 17874 Piece of Cake!</a>

<br>

### 💡 조건

1.  한 변이 **n**인 정사각형 케이크를 **가로 한 번, 세로 한 번** 자른다.

2.  자른 위치는 가장자리에서 각각 h, v만큼 떨어져 있다.

3.  네 조각 중 **가장 큰 조각의 부피**를 출력한다. 케이크 두께는 **4cm**다.

4.  **수학, 기하 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
10 4 7
```

#### 실행결과 1

```py
168
```

#### 예제 2

```py
5 2 2
```

#### 실행결과 2

```py
36
```

#### 예제 3

```py
4 2 1
```

#### 실행결과 3

```py
24
```

<br>

### ⌨️ 문제 풀이

1.  가로로 자르면 길이가 **h와 n-h** 로 나뉘고, 세로로 자르면 **v와 n-v** 로 나뉜다.

2.  가장 큰 조각은 **각 방향에서 더 긴 쪽**을 고른 것이다.

    ```py
    w, h = max(n - a, a), max(n - b, b)
    print(w * h * 4)
    ```

3.  넓이에 두께 4를 곱하면 부피가 된다.

4.  네 조각을 모두 계산해 비교할 필요 없이, **방향마다 따로 최댓값을 고르면** 된다.
    가로와 세로가 서로 독립적이기 때문이다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

n, a, b = map(int, stdin.readline().split())
w, h = max(n - a, a), max(n - b, b)
print(w * h * 4)
```

<br>

### 💾 느낀점

네 조각을 모두 구해 비교하려다가, 가로와 세로를 따로 봐도 된다는 걸 알고 식이 짧아졌다.
두 방향이 독립적인 문제에서는 각각 최적을 고르면 전체 최적이 된다는 점이 눈에 들어왔다.
