---
author: ["Jxun-h"]
title: "[BOJ] 1173 운동 with Python"
date: "2026-12-09 17:15:05+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "구현", "그리디", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/1173" target="_blank">BOJ 1173 운동</a>

<br>

### 💡 조건

1.  다섯 정수 N, m, M, T, R이 주어진다. (1 ≤ N, T, R ≤ 200, 50 ≤ m ≤ M ≤ 200)

2.  1분 동안 **운동하면 맥박이 T만큼 오르고**, 맥박이 M을 넘지 않을 때만 운동할 수 있다.

3.  1분 동안 **휴식하면 맥박이 R만큼 내려가며**, m보다 낮아지면 m이 된다.

4.  초기 맥박은 m이고, **운동을 N분** 하는 데 필요한 전체 시간의 최솟값을 구한다.

5.  N분을 채울 수 없으면 **-1** 을 출력한다.

6.  **구현, 그리디 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
5 70 120 25 15
```

#### 실행결과 1

```py
10
```

#### 예제 2

```py
100 50 100 5 200
```

#### 실행결과 2

```py
109
```

#### 예제 3

```py
1 60 70 11 11
```

#### 실행결과 3

```py
-1
```

#### 예제 4

```py
200 50 200 150 1
```

#### 실행결과 4

```py
30050
```

<br>

### ⌨️ 문제 풀이

1.  운동할 수 있으면 하고, 못 하면 쉬는 것 말고 다른 선택이 없다. 그래서 **매 분을 그대로 흉내 내는** 방식으로 풀었다.

2.  맥박에 T를 더해도 M 이하면 운동한다. 이때 남은 운동 시간 `n` 이 하나 줄고 전체 시간 `t` 가 하나 는다.

    ```py
    if heartbeat + T <= M:
        heartbeat += T
        t += 1
        n -= 1
        tf = 0
    ```

3.  운동할 수 없으면 쉰다. 맥박을 R만큼 내리되 **m보다 낮아지면 m으로 고정**한다.

4.  여기서 `tf` 는 **맥박이 최저값 m까지 내려갔다**는 표시다.
    더 쉬어도 맥박이 내려가지 않으므로, 그 상태에서도 운동을 못 하면 영원히 못 한다.

    ```py
    if tf and heartbeat + T > M:
        t = -1
        break
    ```

5.  이 조건이 곧 **-1 판정**이다. 없으면 무한 반복에 빠진다.

6.  `m + T > M` 인 경우가 바로 그런 상황이고, 위 조건이 첫 휴식 직후에 이를 잡아낸다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

n, m, M, T, R = map(int, stdin.readline().split())

t, tf = 0, 0
heartbeat = m
while n > 0:
    if tf and heartbeat + T > M:
        t = -1
        break

    if heartbeat + T <= M:
        heartbeat += T
        t += 1
        n -= 1
        tf = 0

    elif heartbeat >= m:
        t += 1
        heartbeat -= R
        if heartbeat < m:
            heartbeat = m
            tf = 1

print(t)
```

<br>

### 💾 느낀점

선택지가 둘뿐이고 운동이 항상 이득이라 고민할 것은 없었는데, 끝나지 않는 경우를 어떻게 알아채느냐가 전부였다.
맥박이 더 내려갈 수 없는 상태를 표시해 두는 것으로 그 판정을 끝낼 수 있다는 점이 깔끔했다.
