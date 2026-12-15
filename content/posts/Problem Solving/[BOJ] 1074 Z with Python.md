---
author: ["Jxun-h"]
title: "[BOJ] 1074 Z with Python"
date: "2026-12-15 21:18:00+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "분할 정복", "재귀", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/1074" target="_blank">BOJ 1074 Z</a>

<br>

### 💡 조건

1.  크기가 **2^N × 2^N**인 배열을 **Z 모양**으로 탐색한다.

2.  배열을 네 등분해 **왼쪽 위 → 오른쪽 위 → 왼쪽 아래 → 오른쪽 아래** 순서로 재귀적으로 방문한다.

3.  **r행 c열**을 몇 번째로 방문하는지 출력한다.

4.  **분할 정복, 재귀 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
2 3 1
```

#### 실행결과 1

```py
11
```

#### 예제 2

```py
3 7 7
```

#### 실행결과 2

```py
63
```

#### 예제 3

```py
1 0 0
```

#### 실행결과 3

```py
0
```

#### 예제 4

```py
4 7 7
```

#### 실행결과 4

```py
63
```

<br>

### ⌨️ 문제 풀이

1.  칸을 하나씩 세면 2^N × 2^N이라 끝나지 않는다.
    대신 **찾는 칸이 없는 사분면은 통째로 건너뛴다.**

2.  사분면 안에 목표가 없으면 그 칸 수 `n × n` 을 한 번에 더한다.

    ```py
    if not (x <= r < x + n and y <= c < y + n):
        result += n * n
        return
    ```

3.  목표가 들어 있는 사분면만 **절반 크기로 쪼개** 다시 들어간다.

4.  크기가 1이 되면 그 칸이 목표이므로 지금까지의 합이 답이다.

5.  한 단계마다 사분면 하나만 따라가므로 **깊이가 N**이고, 각 단계에서 네 번만 확인한다.

6.  쪼개지 않고 `(r // 크기)` 와 `(c // 크기)` 로 사분면 번호를 계산해 바로 더해도 된다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

result = 0


def solve(n, x, y):
    global result
    if x == r and y == c:
        print(result)
        return 

    if n == 1:
        result += 1
        return

    if not (x <= r < x + n and y <= c < y + n):
        result += n * n
        return
    solve(n // 2, x, y)
    solve(n // 2, x, y + n // 2)
    solve(n // 2, x + n // 2, y)
    solve(n // 2, x + n // 2, y + n // 2)


n, r, c = map(int, stdin.readline().split())
solve(2 ** n, 0, 0)
```

<br>

### 💾 느낀점

전체를 훑으면 안 되는 크기라, "들어가지 않을 부분은 개수만 더한다"는 분할 정복의 기본 꼴이 그대로 쓰였다.
사분면을 고르는 조건을 좌표 범위로 적어 두니 재귀가 한눈에 들어왔다.
