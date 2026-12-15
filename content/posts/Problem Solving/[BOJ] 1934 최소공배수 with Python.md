---
author: ["Jxun-h"]
title: "[BOJ] 1934 최소공배수 with Python"
date: "2026-12-15 20:10:20+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "수학", "정수론", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/1934" target="_blank">BOJ 1934 최소공배수</a>

<br>

### 💡 조건

1.  두 자연수 A, B의 **최소공배수**를 구한다.

2.  테스트 케이스는 1,000개 이하, A와 B는 45,000 이하다.

3.  **수학, 정수론 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
3
1 45000
6 10
13 17
```

#### 실행결과 1

```py
45000
30
221
```

<br>

### ⌨️ 문제 풀이

1.  `math.lcm` 으로 바로 구할 수 있다.

    ```py
    from math import lcm
    print(lcm(a, b))
    ```

2.  직접 구하려면 **최대공약수로 나눈 뒤 곱한다.** `a // gcd(a,b) * b` 가 그 식이다.

3.  최대공약수는 **유클리드 호제법**으로 구한다.
    큰 수를 작은 수로 나눈 나머지로 바꾸기를 반복하면 된다.

4.  13241(최소공배수)과 같은 내용이고, 테스트 케이스가 여러 개라는 점만 다르다.

<br>

### 🖥 소스 코드

```py
from sys import stdin
from math import lcm
for _ in range(int(stdin.readline())):
    a, b = map(int, stdin.readline().split())
    print(lcm(a, b))
```

<br>

### 💾 느낀점

같은 내용을 묻는 문제를 앞서 풀어 둬서 코드가 그대로 재사용됐다.
표준 라이브러리에 있더라도 호제법의 원리는 알아 두는 편이 낫다고 생각한다.
