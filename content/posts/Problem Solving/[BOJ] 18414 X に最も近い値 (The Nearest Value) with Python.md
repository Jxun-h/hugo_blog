---
author: ["Jxun-h"]
title: "[BOJ] 18414 X に最も近い値 (The Nearest Value) with Python"
date: "2026-12-10 10:05:15+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "구현", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/18414" target="_blank">BOJ 18414 X に最も近い値 (The Nearest Value)</a>

<br>

### 💡 조건

1.  정수 X, L, R이 주어진다.

2.  **L 이상 R 이하의 정수** 중에서 **X와의 차이의 절댓값이 가장 작은** 값을 출력한다.

3.  그런 정수는 정확히 하나만 존재한다.

4.  **구현 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
8 3 6
```

#### 실행결과 1

```py
6
```

#### 예제 2

```py
7 3 10
```

#### 실행결과 2

```py
7
```

#### 예제 3

```py
8 10 10
```

#### 실행결과 3

```py
10
```

<br>

### ⌨️ 문제 풀이

1.  구간 안의 수를 하나씩 보며 **지금까지의 후보보다 X에 가까우면** 바꾸는 방식으로 풀었다.

    ```py
    for i in range(l, r + 1):
        if abs(x - i) < abs(x - ans):
            ans = i
    ```

2.  처음 후보는 아주 큰 값으로 두어 첫 비교에서 반드시 바뀌도록 했다.

3.  X가 구간 안에 있으면 X 자신이 답이고, 왼쪽에 있으면 L, 오른쪽에 있으면 R이 답이 된다.
    조건으로 바로 고르면 반복 없이도 끝난다.

4.  답이 하나뿐이라고 했으므로 같은 거리의 후보가 둘 생기는 경우를 따지지 않아도 된다.

<br>

### 🖥 소스 코드

```py
from sys import stdin
x, l, r = map(int, stdin.readline().split())
ans = int(1e9)
for i in range(l, r + 1):
    if abs(x - i) < abs(x - ans):
        ans = i
print(ans)
```

<br>

### 💾 느낀점

구간을 전부 훑는 대신 세 경우로 나눠 바로 고를 수도 있는 문제였다.
제출할 때는 범위가 작다고 보고 그대로 훑는 쪽을 택했다.
