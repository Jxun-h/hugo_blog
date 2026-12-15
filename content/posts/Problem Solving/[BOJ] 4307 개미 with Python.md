---
author: ["Jxun-h"]
title: "[BOJ] 4307 개미 with Python"
date: "2026-12-15 22:03:20+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "수학", "애드혹", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/4307" target="_blank">BOJ 4307 개미</a>

<br>

### 💡 조건

1.  길이 L인 막대 위에 개미들이 있고, 모두 **1cm/s**로 움직인다.

2.  두 개미가 만나면 **방향을 바꾼다.** 끝에 닿으면 떨어진다.

3.  모든 개미가 떨어지는 데 걸리는 **가장 빠른 시간과 가장 느린 시간**을 출력한다.

4.  **수학, 애드혹 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
2
10 3
2
6
7
214 7
11
12
7
13
176
23
191
```

#### 실행결과 1

```py
4 8
38 207
```

<br>

### ⌨️ 문제 풀이

1.  두 개미가 만나 방향을 바꾸는 것은, **서로 지나쳐 가는 것과 구별되지 않는다.**
    개미를 구분하지 않으면 결과가 같기 때문이다.

2.  그래서 각 개미는 **왼쪽이나 오른쪽으로 끝까지 간다**고 봐도 된다.

3.  한 개미가 떨어지는 시간은 **왼쪽 끝까지의 거리** 또는 **오른쪽 끝까지의 거리**다.

4.  가장 빠른 시간은 개미마다 **가까운 쪽**을 고른 값들의 **최댓값**이고,
    가장 느린 시간은 **먼 쪽**을 고른 값들의 최댓값이다.

5.  모든 개미가 떨어져야 하므로 둘 다 **최댓값**을 취한다는 점이 중요하다.

6.  방향을 바꾸는 과정을 그대로 흉내 내려 하면 복잡해지는데, 관점을 바꾸면 계산 두 번으로 끝난다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

for tc in range(int(stdin.readline())):
    stick_length, ant = map(int, stdin.readline().split())
    ans = [[], []]

    for _ in range(ant):
        pos = int(stdin.readline())

        data = stick_length - pos
        if data > stick_length // 2:
            ans[1].append(data)
            ans[0].append(stick_length - data)

        elif data < stick_length // 2:
            ans[0].append(data)
            ans[1].append(stick_length - data)
        
        else:
            ans[0].append(data)
            ans[1].append(data)

    print(max(ans[0]), max(ans[1]))
```

<br>

### 💾 느낀점

"부딪히면 방향을 바꾼다"를 "그냥 지나간다"로 바꿔 보는 것이 이 문제의 전부였다.
개미를 구별할 필요가 없다는 조건을 읽어 내면 시뮬레이션이 통째로 사라진다.
