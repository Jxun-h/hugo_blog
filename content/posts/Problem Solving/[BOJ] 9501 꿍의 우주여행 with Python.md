---
author: ["Jxun-h"]
title: "[BOJ] 9501 꿍의 우주여행 with Python"
date: "2026-12-15 18:50:35+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "구현", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/9501" target="_blank">BOJ 9501 꿍의 우주여행</a>

<br>

### 💡 조건

1.  우주선마다 **최고속도 v**, **연료량 f**, **연료소비율 c** 가 주어진다.

2.  연료가 떨어지기 전에 **거리 D**까지 갈 수 있는 우주선의 수를 센다.

3.  테스트 케이스마다 그 개수를 출력한다.

4.  **구현 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
2
3 100
52 75 10
88 13 44
56 9 5
2 920368
950 950 1
943 976 1
```

#### 실행결과 1

```py
2
1
```

<br>

### ⌨️ 문제 풀이

1.  연료 f를 소비율 c로 나누면 **날 수 있는 시간**이고, 거기에 속도 v를 곱하면 **갈 수 있는 거리**다.

2.  그 거리가 D 이상이면 도착할 수 있다.

    ```py
    if d <= (v * f / c):
        result += 1
    ```

3.  문제에서 **정수 나눗셈을 조심하라**고 짚어 준 부분이 여기다.
    `f // c` 로 먼저 몫을 구하면 소수점이 날아가 실제보다 짧게 계산된다.
    `v * f / c` 처럼 곱한 뒤 나누거나 실수 나눗셈을 써야 한다.

4.  테스트 케이스마다 센 값을 출력한다.

5.  제출한 코드의 `try`/`except` 는 나눗셈 오류를 대비한 것인데,
    c가 1 이상이라 0으로 나누는 경우는 들어오지 않는다.

<br>

### 🖥 소스 코드

```py
from sys import stdin


for step1 in range(int(stdin.readline().rstrip())):
    n, d = map(int, stdin.readline().rstrip().split())
    result = 0
    for step2 in range(n):
        v, f, c = map(int, stdin.readline().rstrip().split())

        try:
            if d <= (v * f / c):
                result += 1
        except:
            pass

    print(result)
```

<br>

### 💾 느낀점

문제가 직접 "정수 나눗셈을 조심하라"고 적어 준 보기 드문 경우였다.
먼저 나누고 곱하느냐, 곱하고 나누느냐에 따라 답이 갈리는 전형적인 자리라 기억해 둘 만하다.
