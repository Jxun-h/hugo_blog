---
author: ["Jxun-h"]
title: "[BOJ] 9094 수학적 호기심 with Python"
date: "2026-12-15 21:05:10+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "수학", "브루트포스", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/9094" target="_blank">BOJ 9094 수학적 호기심</a>

<br>

### 💡 조건

1.  **0 < a < b < n** 인 정수 쌍 (a, b) 중에서
    **(a² + b² + m) / (ab)** 가 **정수**인 쌍의 개수를 구한다.

2.  n과 m은 100 이하다.

3.  **수학, 브루트포스 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
3
10 1
20 3
30 4
```

#### 실행결과 1

```py
2
4
5
```

<br>

### ⌨️ 문제 풀이

1.  n이 100 이하라 가능한 쌍이 5,000개 정도다. **모두 확인해도** 된다.

2.  a < b 조건을 반복 범위에 넣어 중복을 피했다.

    ```py
    for x in range(1, n):
        for y in range(x+1, n):
    ```

3.  나눈 값이 정수인지는 **`int()` 로 자른 값과 같은지** 비교했다.

    ```py
    tmp = (((x ** 2) + (y ** 2) + m) / (x * y))
    if tmp == int(tmp):
    ```

4.  실수 나눗셈을 쓰므로 값이 커지면 오차가 생길 수 있다.
    `(a² + b² + m) % (a * b) == 0` 으로 보면 **정수 연산**만으로 판정된다.

5.  테스트 케이스마다 개수를 세어 출력한다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

for step in range(int(stdin.readline().rstrip())):
    result = 0
    n, m = map(int, stdin.readline().rstrip().split())

    for x in range(1, n):
        for y in range(x+1, n):
            tmp = (((x ** 2) + (y ** 2) + m) / (x * y))
            if tmp == int(tmp):
                result += 1

    print(result)
```

<br>

### 💾 느낀점

범위가 작아 전부 확인하면 되는 문제였고, 조건을 그대로 옮기는 것이 전부였다.
나누어떨어지는지를 실수 비교로 확인한 부분은 나머지 연산으로 바꾸는 편이 안전하다.
