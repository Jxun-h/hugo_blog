---
author: ["Jxun-h"]
title: "[BOJ] 17944 퐁당퐁당 1 with Python"
date: "2026-12-10 10:00:20+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "구현", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/17944" target="_blank">BOJ 17944 퐁당퐁당 1</a>

<br>

### 💡 조건

1.  N명이 원으로 둘러앉아 퐁당퐁당 게임을 한다.

2.  들어야 하는 팔의 개수는 **1에서 시작해 차례마다 1씩 증가**한다.

3.  개수가 **2 × N** 이 되면 그다음부터 1씩 감소하고, **1** 이 되면 다시 증가한다.

4.  T번째 차례에 들어야 하는 팔의 개수를 출력한다.

5.  **구현 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
4 3
```

#### 실행결과 1

```py
3
```

#### 예제 2

```py
3 7
```

#### 실행결과 2

```py
5
```

<br>

### ⌨️ 문제 풀이

1.  개수가 1과 2N 사이를 **오르내리는** 구조라, 방향을 나타내는 값을 하나 두고 따라가면 된다.

    ```py
    if m == 0:
        result += 1
        if result == n * 2:
            m = 1
    ```

2.  `m` 이 0이면 증가, 1이면 감소다. 끝에 닿는 순간 방향을 바꾼다.

3.  차례를 T번 돌리면 그때의 값이 답이다.

4.  주기가 `2 × (2N - 1)` 이므로 나머지 연산으로 바로 구할 수도 있지만, 한 걸음씩 가는 쪽이 조건을 옮기기 쉬웠다.

5.  경계에 닿는 즉시 방향을 바꾸므로 2N과 1이 연속으로 두 번 나오지 않는다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

n, t = map(int, stdin.readline().rstrip().split())
result = 0
m = 0

for step in range(t):
    if m == 0:
        result += 1
        if result == n * 2:
            m = 1
    elif m == 1:
        result -= 1
        if result == 1:
            m = 0

print(result)
```

<br>

### 💾 느낀점

값이 오르내리는 패턴은 방향 변수 하나로 정리되는데, 방향을 언제 바꾸는지가 경계와 맞물려 있어 조심스러웠다.
식으로 접을 수도 있었지만 차례를 하나씩 따라가는 쪽이 문제 설명과 그대로 겹쳐서 택했다.
