---
author: ["Jxun-h"]
title: "[BOJ] 2166 다각형의 면적 with Python"
date: "2026-12-15 21:45:25+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "기하학", "수학", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/2166" target="_blank">BOJ 2166 다각형의 면적</a>

<br>

### 💡 조건

1.  2차원 평면에 점 N개로 이루어진 **다각형**이 주어진다.

2.  다각형의 **면적**을 소수점 첫째 자리까지 출력한다.

3.  N은 10,000 이하다.

4.  **기하, 수학 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
4
0 0
0 10
10 10
10 0
```

#### 실행결과 1

```py
100.0
```

<br>

### ⌨️ 문제 풀이

1.  다각형의 면적은 **신발끈 공식**으로 구한다.
    이웃한 두 점의 좌표를 엇갈려 곱해 더한 두 값의 **차의 절반**이다.

    ```py
    a += edges[i][0] * edges[i + 1][1]
    b += edges[i][1] * edges[i + 1][0]
    ```

2.  마지막 점과 첫 점을 이어야 하므로 리스트 끝에 첫 점을 한 번 더 붙였다.

3.  점의 순서가 시계 방향이면 차가 음수가 되므로 **절댓값**을 취해야 한다.

4.  **제출한 코드는 `b > a` 인 경우에 `(a + b) / 2` 를 출력한다.**
    올바른 값은 `(b - a) / 2` 다.
    예를 들어 `(1,1) (1,11) (11,11) (11,1)` 순서(시계 방향)로 주면 정답은 100인데 144를 출력한다.
    예제와 채점 데이터가 반시계 방향이라 통과한 것으로 보인다.

5.  `abs(a - b) / 2` 한 줄로 두면 방향에 상관없이 맞는다.

<br>

### 🖥 소스 코드

```py
from sys import stdin
edges = []
step = int(stdin.readline())
for i in range(step):
    edges.append(list(map(int, stdin.readline().split())))
edges.append(edges[0])

a, b = 0, 0
for i in range(step):
    a += edges[i][0] * edges[i + 1][1]
    b += edges[i][1] * edges[i + 1][0]

if b > a:
    print(round((a + b) / 2, 1))
else:
    print(round((a - b) / 2, 1))
```

<br>

### 💾 느낀점

신발끈 공식 자체는 한 줄인데, 점의 방향에 따라 부호가 바뀐다는 점이 함정이었다.
절댓값 대신 조건문으로 갈랐다가 한쪽 식이 어긋났고, 채점 데이터가 그 경우를 덮지 못해 그대로 통과했다.
