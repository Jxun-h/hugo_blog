---
author: ["Jxun-h"]
title: "[BOJ] 15059 Hard choice with Python"
date: "2026-12-10 09:18:30+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "구현", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/15059" target="_blank">BOJ 15059 Hard choice</a>

<br>

### 💡 조건

1.  첫 줄에 치킨·소고기·파스타 **기내식의 재고**가, 둘째 줄에 **승객들이 고른 수**가 주어진다. (0 이상 100 이하)

2.  각 종류마다 재고가 모자란 만큼의 승객은 원하는 기내식을 받지 못한다.

3.  **원하는 기내식을 받지 못하는 승객의 수**를 출력한다.

4.  **구현 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
80 20 40
45 23 48
```

#### 실행결과 1

```py
11
```

#### 예제 2

```py
0 0 0
100 100 100
```

#### 실행결과 2

```py
300
```

#### 예제 3

```py
41 42 43
41 42 43
```

#### 실행결과 3

```py
0
```

<br>

### ⌨️ 문제 풀이

1.  종류끼리는 서로 바꿔 줄 수 없으므로 **각 종류를 따로** 보면 된다.

2.  재고가 요청보다 많거나 같으면 부족한 사람이 없고, 모자라면 그 차이만큼이 못 받는 사람이다.

    ```py
    if supply[i] >= demand[i]:
        result[i] = 0
    else:
        result[i] = demand[i] - supply[i]
    ```

3.  세 종류의 부족분을 모두 더한 값이 답이다.

4.  남는 재고는 다른 종류에 쓸 수 없으므로 더하거나 빼지 않는다.

5.  `max(0, demand - supply)` 로 적으면 분기 없이 한 줄로 줄어든다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

supply = list(map(int, stdin.readline().split()))
demand = list(map(int, stdin.readline().split()))
result = [0 for _ in range(len(supply))]

for i in range(len(supply)):
    if supply[i] >= demand[i]:
        result[i] = 0
    else:
        result[i] = demand[i] - supply[i]

print(sum(result))
```

<br>

### 💾 느낀점

남는 재고를 다른 종류에 돌릴 수 없다는 점만 확인하면 종류별 뺄셈으로 끝나는 문제였다.
음수가 되지 않게 막는 부분을 조건문으로 적었는데, `max` 를 쓰는 쪽이 더 간결했을 것 같다.
