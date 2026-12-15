---
author: ["Jxun-h"]
title: "[BOJ] 4619 루트 with Python"
date: "2026-12-15 20:36:35+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "수학", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/4619" target="_blank">BOJ 4619 루트</a>

<br>

### 💡 조건

1.  양의 정수 **B**와 **N**이 주어진다.

2.  **A^N 이 B에 가장 가까운** 정수 A를 출력한다.

3.  B는 1,000,000 이하, N은 9 이하다. 0 0이 나오면 끝난다.

4.  **수학 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
4 3
5 3
27 3
750 5
1000 5
2000 5
3000 5
1000000 5
0 0
```

#### 실행결과 1

```py
1
2
3
4
4
4
5
16
```

<br>

### ⌨️ 문제 풀이

1.  A를 1부터 올려 가며 `|B - A^N|` 을 계산한다.

2.  A가 커질수록 A^N은 커지므로, **거리가 한 번 늘어나기 시작하면** 그 전이 가장 가까운 값이다.

    ```py
    k = abs(b - (step ** n))
    if s > k:
        s = k
        result = step
    else:
        break
    ```

3.  그래서 끝까지 돌 필요 없이 **거리가 늘어나는 순간 멈추면** 된다.

4.  B가 100만이고 N이 1이어도 A가 100만까지 가지만, 거리가 단조로워 금방 끝난다.

5.  `round(B ** (1/N))` 근처만 확인하는 방법도 있는데, 실수 제곱근의 오차 때문에
    양옆을 함께 비교해야 한다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

while 1:
    b, n = map(int, stdin.readline().rstrip().split())

    if b == 0 and n == 0:
        break

    else:
        s = 9999999999999999

        for step in range(1, 10000000000):
            k = abs(b - (step ** n))
            if s > k:
                s = k
                result = step
            else:
                break

    print(result)
```

<br>

### 💾 느낀점

거리가 줄다가 늘어나는 모양이라는 것을 알면 반복을 중간에 끊을 수 있다.
실수 거듭제곱근으로 바로 구하려다 오차가 걱정돼, 정수로 올려 가며 비교하는 쪽을 택한 것으로 보인다.
