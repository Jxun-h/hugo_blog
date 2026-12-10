---
author: ["Jxun-h"]
title: "[BOJ] 17256 달달함이 넘쳐흘러 with Python"
date: "2026-12-10 09:52:25+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "구현", "수학", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/17256" target="_blank">BOJ 17256 달달함이 넘쳐흘러</a>

<br>

### 💡 조건

1.  케이크 수는 세 자연수의 순서쌍 (x, y, z) 다. (1 ≤ 각 값 ≤ 100)

2.  연산은 **a 🍰 b = (a.z + b.x, a.y × b.y, a.x + b.z)** 로 정의된다.

3.  a와 c가 주어질 때 **a 🍰 b = c** 를 만족하는 b를 구한다.

4.  b는 항상 유일하게 존재하도록 주어진다.

5.  **구현, 수학 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
15 16 17
19 32 90
```

#### 실행결과 1

```py
2 2 75
```

#### 예제 2

```py
15 8 15
22 8 22
```

#### 실행결과 2

```py
7 1 7
```

<br>

### ⌨️ 문제 풀이

1.  정의를 자리마다 풀어 쓰면 b의 각 값이 바로 나온다.

2.  첫 자리는 `a.z + b.x = c.x` 이므로 **b.x = c.x - a.z** 다.

3.  둘째 자리는 `a.y × b.y = c.y` 이므로 **b.y = c.y ÷ a.y** 다. 나누어떨어지도록 주어지므로 `//` 를 썼다.

4.  셋째 자리는 `a.x + b.z = c.z` 이므로 **b.z = c.z - a.x** 다.

    ```py
    print(c[0]-a[2], c[1]//a[1], c[2]-a[0])
    ```

5.  첫 자리와 셋째 자리에서 **a의 z와 x가 엇갈려** 들어간다는 점이 이 연산의 특징이다.

6.  세 식이 서로 독립이라 한 줄로 출력할 수 있다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

a = list(map(int, stdin.readline().rstrip().split()))
c = list(map(int, stdin.readline().rstrip().split()))

print(c[0]-a[2], c[1]//a[1], c[2]- a[0])
```

<br>

### 💾 느낀점

연산의 정의를 그대로 뒤집으면 끝나는 문제인데, 자리가 엇갈려 있어 식을 적을 때 한 번 더 확인했다.
새로 정의된 연산을 다루는 문제는 정의를 자리별로 나눠 적어 두는 것이 가장 안전한 것 같다.
