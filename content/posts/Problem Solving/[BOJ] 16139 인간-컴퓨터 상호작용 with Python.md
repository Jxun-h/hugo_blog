---
author: ["Jxun-h"]
title: "[BOJ] 16139 인간-컴퓨터 상호작용 with Python"
date: "2026-12-15 22:30:05+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "누적 합", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/16139" target="_blank">BOJ 16139 인간-컴퓨터 상호작용</a>

<br>

### 💡 조건

1.  문자열 S와 질의가 주어진다.

2.  각 질의는 **알파벳 하나와 구간 [l, r]** 이고, 그 구간에 **그 알파벳이 몇 번 나오는지** 묻는다.

3.  질의가 매우 많다.

4.  **누적 합 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
seungjaehwang
4
a 0 5
a 0 6
a 6 10
a 7 10
```

#### 실행결과 1

```py
0
1
2
1
```

<br>

### ⌨️ 문제 풀이

1.  질의마다 구간을 세면 느리므로, **알파벳마다 누적 개수 배열**을 만들어 둔다.

    ```py
    dp = {chr(x + 97): [0 for _ in range(len(s))] for x in range(26)}
    ```

2.  각 위치까지 그 알파벳이 몇 번 나왔는지 앞에서부터 채운다.

    ```py
    temp = 1 if s[i] == k else 0
    dp[k][i] = dp[k][i - 1] + temp
    ```

3.  질의는 **두 누적값의 차이**로 답한다.

4.  알파벳이 26개뿐이라 배열을 26개 만들어도 메모리가 감당된다.

5.  문자열에 실제로 나오는 알파벳만 채우면 준비 시간을 줄일 수 있다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

s = stdin.readline().rstrip()
q = int(stdin.readline())
dp = {chr(x + 97): [0 for _ in range(len(s))] for x in range(26)}

for k in set(s):
    if s[0] == k:
        dp[k][0] = 1

    for i in range(1, len(s)):
        temp = 1 if s[i] == k else 0
        dp[k][i] = dp[k][i - 1] + temp


for _ in range(q):
    data = stdin.readline().split()
    alpha, l, r = data[0], int(data[1]), int(data[2])

    temp = dp[alpha][l-1] if l - 1 >= 0 else 0

    print(dp[alpha][r] - temp)
```

<br>

### 💾 느낀점

누적 합을 알파벳별로 따로 만든다는 발상만 하면 질의가 상수 시간으로 끝난다.
종류가 26개로 제한돼 있다는 조건이 이 방법을 가능하게 만든 전제였다.
