---
author: ["Jxun-h"]
title: "[BOJ] 2721 삼각수의 합 with Python"
date: "2026-12-15 17:52:25+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "구현", "수학", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/2721" target="_blank">BOJ 2721 삼각수의 합</a>

<br>

### 💡 조건

1.  n번째 삼각수 T(n)은 1부터 n까지의 합이다.

2.  가중치를 부여한 삼각수의 합 **W(n) = Σ(k=1..n) k × T(k+1)** 을 구한다.

3.  테스트 케이스가 여러 개 주어지고, n은 300 이하이다.

4.  **구현, 수학 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
4
3
4
5
10
```

#### 실행결과 1

```py
45
105
210
2145
```

<br>

### ⌨️ 문제 풀이

1.  식을 그대로 옮기면 된다.
    k를 1부터 n까지 돌면서 **T(k+1) × k** 를 더한다.

2.  T(k+1)은 1부터 k+1까지의 합이므로 `range(1, x+2)` 의 합으로 구했다.

    ```py
    for x in range(1, n+1):
        result += sum([i for i in range(1, x+2)]) * x
    ```

3.  n이 300 이하라 삼각수를 매번 더해 구해도 충분하다.
    `(k+1)(k+2)/2` 로 바로 계산하면 반복이 한 겹 줄어든다.

4.  테스트 케이스마다 결과를 한 줄씩 출력한다.

5.  n이 커지는 문제였다면 삼각수를 미리 구해 두고 재사용해야 했을 것이다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

t = int(stdin.readline().rstrip())
for step in range(t):
    n = int(stdin.readline().rstrip())
    result = 0

    for x in range(1, n+1):
        result += sum([i for i in range(1, x+2)]) * x

    print(result)
```

<br>

### 💾 느낀점

식이 그대로 주어져 있어서 옮겨 적는 것이 전부였지만, 안쪽에서 매번 합을 구하는 구조가 눈에 걸린다.
입력 크기가 작아 통과했을 뿐 식으로 바꿀 수 있는 자리는 바꿔 두는 습관이 필요하다고 느꼈다.
