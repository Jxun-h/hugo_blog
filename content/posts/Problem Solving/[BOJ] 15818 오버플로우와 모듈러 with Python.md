---
author: ["Jxun-h"]
title: "[BOJ] 15818 오버플로우와 모듈러 with Python"
date: "2026-12-15 19:42:05+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "수학", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/15818" target="_blank">BOJ 15818 오버플로우와 모듈러</a>

<br>

### 💡 조건

1.  정수 **N개의 곱**을 **M으로 나눈 나머지**를 출력한다.

2.  곱이 매우 커질 수 있다.

3.  **수학 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
1 10
9999
```

#### 실행결과 1

```py
9
```

#### 예제 2

```py
2 1000000007
2147483647 2147483647
```

#### 실행결과 2

```py
850618742
```

#### 예제 3

```py
10 9999
100 100 100 100 100 100 100 100 100 100
```

#### 실행결과 3

```py
1
```

<br>

### ⌨️ 문제 풀이

1.  문제 지문이 직접 알려 주듯 `(A × B) % M = ((A % M) × (B % M)) % M` 이다.
    그래서 **곱할 때마다 나머지를 취해도** 결과가 같다.

2.  제출한 코드는 파이썬이라 **끝까지 곱한 뒤 한 번만** 나머지를 구했다.

    ```py
    for step in range(n):
        num *= arr[step]
    print(num % m)
    ```

3.  파이썬은 정수 자릿수 제한이 없어 이렇게 해도 틀리지 않는다.
    다만 수가 커질수록 곱셈 자체가 느려지므로, **중간에 나머지를 취하는 쪽이 빠르다.**

4.  다른 언어에서는 중간에 나머지를 취하지 않으면 오버플로로 값이 망가진다.
    이 문제는 그 점을 설명하려고 만들어진 문제다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

n, m = map(int, stdin.readline().rstrip().split())
num = 1
arr = list(map(int, stdin.readline().rstrip().split()))

for step in range(n):
    num *= arr[step]

print(num % m)
```

<br>

### 💾 느낀점

문제가 오버플로를 설명하려고 만들어진 것이라, 파이썬으로 풀면 의도한 함정이 작동하지 않는다.
그래도 중간에 나머지를 취하는 편이 속도 면에서 낫다는 점은 파이썬에서도 그대로 통한다.
