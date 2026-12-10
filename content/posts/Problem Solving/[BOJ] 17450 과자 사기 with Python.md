---
author: ["Jxun-h"]
title: "[BOJ] 17450 과자 사기 with Python"
date: "2026-12-10 09:55:05+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "구현", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/17450" target="_blank">BOJ 17450 과자 사기</a>

<br>

### 💡 조건

1.  과자 S, N, U의 **한 봉지 가격과 무게**가 주어진다.

2.  한 종류만 골라 **10봉지**를 산다.

3.  총 금액이 **5,000원 이상이면 500원을 할인**받는다. 할인은 한 번만 적용된다.

4.  **가성비(총 무게 ÷ 실제 지불 금액)** 가 가장 높은 과자의 이름을 출력한다.

5.  세 과자의 가성비는 모두 다르다.

6.  **구현 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
8 5
6 6
7 5
```

#### 실행결과 1

```py
N
```

<br>

### ⌨️ 문제 풀이

1.  후보가 셋뿐이므로 **각각의 가성비를 구해 가장 큰 것**을 고르면 된다.

2.  10봉지 값이 5,000원 이상인지 먼저 보고 할인액을 정한다.

    ```py
    if a * 10 >= 5000:
        disc = 500
    else:
        disc = 0
    ```

3.  가성비는 **무게 10봉지 합 ÷ 할인 적용 후 금액**이다.

    ```py
    result = b * 10 / (a * 10 - disc)
    ```

4.  지금까지의 최고값보다 크면 이름을 갱신한다. 세 가성비가 모두 다르므로 동점 처리가 필요 없다.

5.  입력을 읽으면서 바로 비교하므로 값을 모아 둘 필요가 없다.

6.  나눗셈을 실수로 하기 때문에 값이 비슷해도 구분된다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

arr = ['S', 'N', 'U']
k = -1
for step in range(3):
    a, b = map(int, stdin.readline().split())

    if a * 10 >= 5000:
        disc = 500
    else:
        disc = 0

    result = b * 10 / (a * 10 - disc)

    if result > k:
        k = result
        msg = arr[step]

print(msg)
```

<br>

### 💾 느낀점

할인 조건이 붙어 있어 복잡해 보였지만, 한 종류만 10봉지 산다는 조건이 경우를 셋으로 줄여 줬다.
읽으면서 바로 비교하는 방식이라 코드가 짧게 끝났다.
