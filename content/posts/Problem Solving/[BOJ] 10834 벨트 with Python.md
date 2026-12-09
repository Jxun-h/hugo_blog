---
author: ["Jxun-h"]
title: "[BOJ] 10834 벨트 with Python"
date: "2026-12-09 11:12:25+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "구현", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/10834" target="_blank">BOJ 10834 벨트</a>

<br>

### 💡 조건

1.  바퀴들이 한 줄로 놓여 있고, 이웃한 두 바퀴는 벨트로 이어져 있다.

2.  벨트는 **0자 형태(0)** 와 **8자 형태(1)** 가 있고, 꼬인 벨트는 회전 **방향을 뒤집는다.**

3.  벨트마다 두 바퀴의 **회전수 비**가 주어진다.

4.  첫 바퀴를 시계 방향으로 한 번 돌렸을 때 마지막 바퀴의 **방향과 회전수**를 출력한다.

5.  **구현 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
3
1 2 0
1 5 1
2 1 0
```

#### 실행결과 1

```py
1 5
```

#### 예제 2

```py
4
1 10 1
2 1 1
5 6 0
3 2 0
```

#### 실행결과 2

```py
0 4
```

<br>

### ⌨️ 문제 풀이

1.  회전수는 벨트를 지날 때마다 **비율을 곱해 나가면** 된다.
    `a` 번 도는 동안 `b` 번 돈다면 `b / a` 배다.

    ```py
    k = (k / a) * b
    ```

2.  방향은 **꼬인 벨트를 지날 때마다 뒤집힌다.**
    그래서 참·거짓 하나로 들고 다니며 뒤집기만 하면 된다.

    ```py
    if c == 1:
        if cycle:
            cycle = 0
        else:
            cycle = 1
    ```

3.  꼬인 벨트가 짝수 개면 원래 방향으로 돌아오므로, 개수를 세지 않고 **번갈아 뒤집는 것**으로 충분하다.

4.  마지막에 방향에 따라 0 또는 1을 먼저 출력하고, 회전수를 정수로 바꿔 출력한다.

5.  답이 정수임이 보장되는 문제라 마지막에 `int` 로 바꿔 출력했다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

cycle = 1
k = 1

for step in range(int(stdin.readline().rstrip())):
    a, b, c = map(int, stdin.readline().rstrip().split())

    if c == 1:
        if cycle:
            cycle = 0
        else:
            cycle = 1

    k = (k / a) * b

if cycle:
    print(0, int(k))
else:
    print(1, int(k))
```

<br>

### 💾 느낀점

벨트를 하나씩 따라가며 상태를 갱신하는 구조라, 실제로 들고 다닐 값은 **회전수와 방향 두 개**뿐이었다.
꼬임을 셀 필요 없이 그때그때 뒤집으면 된다는 점이, 상태를 작게 유지하는 좋은 예였다.
