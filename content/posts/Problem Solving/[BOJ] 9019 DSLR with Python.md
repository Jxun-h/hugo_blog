---
author: ["Jxun-h"]
title: "[BOJ] 9019 DSLR with Python"
date: "2026-12-07 18:00:00+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "BFS", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/9019" target="_blank">BOJ 9019 DSLR</a>

<br>

### 💡 조건

1.  네 개의 명령어 **D, S, L, R** 을 이용하는 간단한 계산기가 있다.  
    레지스터에는 **0 이상 10,000 미만**의 십진수를 저장할 수 있다.

2.  **D** 는 n을 두 배로 바꾼다. 결과가 9999보다 크면 10000으로 나눈 나머지를 취한다. 즉 `2n mod 10000` 이다.

3.  **S** 는 n에서 1을 뺀 `n-1` 을 저장한다. n이 0이라면 **9999** 가 저장된다.

4.  **L** 은 각 자릿수를 왼편으로 회전시킨다. 네 자릿수는 왼편부터 `d2, d3, d4, d1` 이 된다.

5.  **R** 은 각 자릿수를 오른편으로 회전시킨다. 네 자릿수는 왼편부터 `d4, d1, d2, d3` 이 된다.

6.  자릿수에 0이 포함된 경우에 주의해야 한다. 1000에 L 을 적용하면 0001 이므로 결과는 **1**, R 을 적용하면 0100 이므로 결과는 **100** 이다.

7.  A를 B로 바꾸는 **최소한의 명령어 나열**을 출력한다. 여러 가지면 아무거나 출력해도 된다.

8.  **BFS 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
3
1234 3412
1000 1
1 16
```

#### 실행결과 1

```py
LL
L
DDDD
```

<br>

### ⌨️ 문제 풀이

1.  레지스터 값 하나가 **상태**이고 명령어 네 개가 **간선**이다.  
    상태가 0부터 9999까지 1만 개뿐이라 BFS 로 전부 훑을 수 있다.

2.  큐에는 `(값, 지금까지의 명령어 문자열)` 을 같이 넣는다.  
    경로를 역추적하지 않고 문자열을 들고 다니는 방식이다.

    ```py
    q.append((a, ''))
    ```

3.  `visited` 는 1이 "아직 안 갔다"는 뜻이다. 방문하면 0으로 바꾼다.

4.  **D** 는 `(a * 2) % 10000` 그대로 계산한다.

5.  **S** 는 `a - 1` 인데 0에서는 -1 이 되므로 9999로 바꿔 준다.

    ```py
    temp = a - 1
    if temp < 0:
        temp = 9999
    ```

6.  **L** 과 **R** 은 자릿수를 돌려야 하므로 문자열로 바꿔서 처리한다.  
    이때 **네 자리가 안 되면 앞에 0을 채워야** 한다. 123 은 0123 으로 봐야 회전이 맞는다.

    ```py
    s_a = str(a)
    while len(s_a) < 4:
        s_a = '0' + s_a
    ```

7.  L 은 `s_a[1:] + s_a[0]`, R 은 `s_a[-1] + s_a[:-1]` 로 만든다. 그 뒤 다시 정수로 바꾼다.

8.  큐에서 꺼낸 값이 B 와 같으면 그때까지 쌓인 문자열이 답이다. BFS 라 가장 짧은 명령어 나열이 먼저 나온다.

9.  테스트 케이스마다 `visited` 를 새로 만들어야 앞 케이스의 방문 기록이 남지 않는다.

<br>

### 🖥 소스 코드

```py
from collections import deque
from sys import stdin


def solve(a, b):
    q = deque()
    q.append((a, ''))
    visited[a] = 0

    while q:

        a, command = q.popleft()

        if a == b:
            return command

        temp = (a * 2) % 10000
        if visited[temp]:
            q.append((temp, command + 'D'))
            visited[temp] = 0

        temp = a - 1
        if temp < 0:
            temp = 9999
        if visited[temp]:
            q.append((temp, command + 'S'))
            visited[temp] = 0

        s_a = str(a)
        while len(s_a) < 4:
            s_a = '0' + s_a
        temp = s_a[1:] + s_a[0]
        if temp == '0000':
            temp = 0
        else:
            temp = int(temp)
        if visited[temp]:
            q.append((temp, command + 'L'))
            visited[temp] = 0

        s_a = str(a)
        while len(s_a) < 4:
            s_a = '0' + s_a
        temp = s_a[-1] + s_a[:-1]
        if temp == '0000':
            temp = 0
        else:
            temp = int(temp)
        if visited[temp]:
            q.append((temp, command + 'R'))
            visited[temp] = 0


for _ in range(int(stdin.readline())):
    a, b = map(int, stdin.readline().split())
    visited = [1 for __ in range(10000)]

    print(solve(a, b))
```

<br>

### 💾 느낀점

1.  **상태가 1만 개뿐**이라는 걸 깨닫고 나니 문제가 간단해졌다.  
    명령어 네 개가 어떻게 생겼든 결국 정점 1만 개짜리 그래프다.

2.  명령어 문자열을 큐에 같이 넣는 방식은 메모리가 좀 아깝지만 구현이 훨씬 편했다.  
    부모를 기록해 두고 역추적하는 방법도 있는데, 이 크기에서는 그냥 들고 다녀도 됐다.

3.  **0 채우기**를 빼먹으면 L, R 이 전부 틀어진다.  
    `zfill` 을 써도 되는데 그땐 `while` 로 붙였다.

4.  "여러 가지면 아무거나"라는 조건 덕분에 BFS 가 처음 찾은 걸 그대로 내면 됐다.  
    사전순 같은 조건이 붙었으면 명령어를 보는 순서까지 신경 써야 했을 것이다.
