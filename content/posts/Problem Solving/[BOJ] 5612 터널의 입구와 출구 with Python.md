---
author: ["Jxun-h"]
title: "[BOJ] 5612 터널의 입구와 출구 with Python"
date: "2026-12-15 18:33:30+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "구현", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/5612" target="_blank">BOJ 5612 터널의 입구와 출구</a>

<br>

### 💡 조건

1.  터널의 입구와 출구에서 **1분마다 통과한 차량 수**가 n줄 주어진다.

2.  조사 시작 시점에 터널 안에 있던 차량 수 m이 주어진다.

3.  j분이 지난 시점의 차량 수를 Sj라고 할 때(**j = 0 ~ n**), **Sj의 최댓값**을 출력한다.

4.  차량 수가 **한 번이라도 0보다 작아지면** 0을 출력한다.

5.  **구현 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
3
2
2 3
2 3
4 1
```

#### 실행결과 1

```py
3
```

#### 예제 2

```py
3
2
2 3
2 4
4 1
```

#### 실행결과 2

```py
0
```

#### 예제 3

```py
3
2
2 3
2 3
1 0
```

#### 실행결과 3

```py
1
```

<br>

### ⌨️ 문제 풀이

1.  매분 `들어온 차 - 나간 차` 를 더해 가면서 그때그때의 차량 수를 추적한다.

    ```py
    t += a - b
    if t < 0:
        result = 0
        break
    ```

2.  음수가 되는 순간 답이 0으로 정해지므로 바로 멈춘다.

3.  첫 분은 시작 차량 수 m에서 출발하므로 따로 처리했다.

4.  **이 코드는 j = 0일 때, 즉 시작 시점의 m 자체는 최댓값 후보로 보지 않는다.**
    그래서 m이 이후의 어느 시점보다 클 때 답이 작게 나온다.
    문제의 세 번째 예제(`3 / 2 / 2 3 / 2 3 / 1 0`)가 그런 경우로,
    정답은 2(시작 시점)인데 이 코드는 1을 출력한다.
    아래 **실행결과 3** 이 예제 출력과 다른 이유가 이것이다.

5.  `result` 를 0이 아니라 m으로 시작하면 그대로 해결된다.
    제출 당시에는 통과했지만, 조건의 `j = 0` 을 놓친 코드다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

n = int(stdin.readline().rstrip())
m = int(stdin.readline().rstrip())
result, t = 0, 0

for step in range(n):
    a, b = map(int, stdin.readline().rstrip().split())
    if step == 0:
        if m + a - b < 0:
            result = 0
            break

        elif t < (m + a - b):
            t = (m + a - b)
    else:
        t += a - b
        if t < 0:
            result = 0
            break

    if t > result:
        result = t

print(result)
```

<br>

### 💾 느낀점

누적 합을 따라가며 최댓값을 보는 문제인데, 시작 시점을 후보에서 빠뜨렸다.
예제 출력과 다른데도 통과했다는 점에서, 예제를 직접 돌려 보는 것이 왜 필요한지 보여 주는 사례가 됐다.
