---
author: ["Jxun-h"]
title: "[BOJ] 2738 행렬 덧셈 with Python"
date: "2026-12-15 17:52:30+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "구현", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/2738" target="_blank">BOJ 2738 행렬 덧셈</a>

<br>

### 💡 조건

1.  N × M 크기의 두 행렬 A와 B가 주어진다.

2.  **두 행렬을 더한 결과**를 출력한다. 원소는 공백으로 구분한다.

3.  N과 M은 100 이하, 원소는 절댓값이 100 이하인 정수다.

4.  **구현 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
3 3
1 1 1
2 2 2
0 1 0
3 3 3
4 4 4
5 5 100
```

#### 실행결과 1

```py
4 4 4
6 6 6
5 6 100
```

<br>

### ⌨️ 문제 풀이

1.  A를 먼저 2차원 리스트로 읽어 둔다.

2.  B는 따로 저장하지 않고 **읽는 자리에서 바로 A에 더했다.**
    행 단위로 읽으므로 한 줄씩 처리하면 된다.

    ```py
    temp = list(map(int, stdin.readline().split()))
    for j in range(m):
        answer[i][j] += temp[j]
    ```

3.  출력은 행마다 `print(*i)` 로 풀어 찍으면 공백으로 구분된다.

4.  B를 통째로 저장하지 않아 쓰는 메모리가 절반이다. 크기가 작아 차이는 없지만 습관으로 그렇게 썼다.

<br>

### 🖥 소스 코드

```py
from sys import stdin
n, m = map(int, stdin.readline().split())
answer = []

for i in range(n):
    answer.append(list(map(int, stdin.readline().split())))

for i in range(n):
    temp = list(map(int, stdin.readline().split()))
    for j in range(m):
        answer[i][j] += temp[j]
for i in answer:
    print(*i)
```

<br>

### 💾 느낀점

행렬 덧셈은 같은 자리끼리 더하는 것이 전부라 반복문 두 겹이면 끝난다.
B를 저장하지 않고 읽으면서 바로 더하는 방식이 코드도 더 짧아졌다.
