---
author: ["Jxun-h"]
title: "[BOJ] 14579 덧셈과 곱셈 with Python"
date: "2026-12-15 19:26:20+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "수학", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/14579" target="_blank">BOJ 14579 덧셈과 곱셈</a>

<br>

### 💡 조건

1.  a부터 b까지의 각 수에 대해 **1부터 그 수까지의 합**을 구한다.

2.  그 값들을 **모두 곱한 뒤 14579로 나눈 나머지**를 출력한다.

3.  a와 b는 1,000 이하다.

4.  **수학 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
3 5
```

#### 실행결과 1

```py
900
```

<br>

### ⌨️ 문제 풀이

1.  1부터 k까지의 합은 삼각수 `k(k+1)/2` 다.
    제출한 코드는 반복으로 더해 구했다.

    ```py
    for x in range(1, step + 1):
        tmp += x
    ```

2.  a부터 b까지 그 값을 모두 곱한다.

3.  마지막에 한 번만 나머지를 구했다.
    **파이썬은 정수가 커져도 넘치지 않아** 가능한 방식이다.

    ```py
    print(result % 14579)
    ```

4.  다른 언어라면 **곱할 때마다 나머지를 취해야** 한다.
    나머지 연산은 곱셈과 순서를 바꿔도 결과가 같다.

5.  b가 1,000이라 삼각수를 반복으로 구해도 부담이 없지만, 공식을 쓰면 반복이 한 겹 줄어든다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

a, b = map(int, stdin.readline().rstrip().split())
result = 1

for step in range(a, b + 1):
    tmp = 0
    for x in range(1, step + 1):
        tmp += x

    result *= tmp

print(result % 14579)
```

<br>

### 💾 느낀점

곱이 엄청나게 커지는데도 마지막에 한 번만 나머지를 취해 통과하는 것은 파이썬이라 가능한 일이었다.
나머지를 언제 취해도 되는 이유를 알고 쓰는 것과 그냥 끝에 붙이는 것은 다르다고 생각해 정리해 두었다.
