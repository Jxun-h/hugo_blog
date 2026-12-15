---
author: ["Jxun-h"]
title: "[BOJ] 2609 최대공약수와 최소공배수 with Python"
date: "2026-12-15 20:25:05+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "수학", "정수론", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/2609" target="_blank">BOJ 2609 최대공약수와 최소공배수</a>

<br>

### 💡 조건

1.  두 자연수의 **최대공약수**와 **최소공배수**를 구한다.

2.  각각 한 줄씩 출력한다.

3.  두 수는 10,000 이하다.

4.  **수학, 정수론 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
24 18
```

#### 실행결과 1

```py
6
72
```

<br>

### ⌨️ 문제 풀이

1.  표준 라이브러리에 둘 다 있다.

    ```py
    from math import gcd, lcm
    print(gcd(a, b), lcm(a, b), sep='\n')
    ```

2.  `sep` 에 줄바꿈을 주면 두 값을 한 번의 `print` 로 두 줄에 찍을 수 있다.

3.  직접 구한다면 최대공약수는 **유클리드 호제법**,
    최소공배수는 **두 수의 곱을 최대공약수로 나눈 값**이다.

4.  호제법은 큰 수를 작은 수로 나눈 나머지로 바꾸기를 나머지가 0이 될 때까지 반복한다.

<br>

### 🖥 소스 코드

```py
from sys import stdin
from math import gcd, lcm

a, b = map(int, stdin.readline().split())
print(gcd(a, b), lcm(a, b), sep='\n')
```

<br>

### 💾 느낀점

두 개념을 한 문제에서 묻는 기본 문제라, 둘의 관계를 정리해 두기 좋았다.
`sep` 로 줄바꿈을 주는 출력 방법은 여러 값을 줄 단위로 찍을 때 종종 쓰인다.
