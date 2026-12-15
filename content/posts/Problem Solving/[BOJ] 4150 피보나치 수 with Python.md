---
author: ["Jxun-h"]
title: "[BOJ] 4150 피보나치 수 with Python"
date: "2026-12-15 20:36:05+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "수학", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/4150" target="_blank">BOJ 4150 피보나치 수</a>

<br>

### 💡 조건

1.  **피보나치 수** f(n)을 출력한다.

2.  f(1) = f(2) = 1이고, 그 뒤는 앞 두 항의 합이다.

3.  n이 커서 결과가 매우 큰 수가 된다.

4.  **수학 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
100
```

#### 실행결과 1

```py
354224848179261915075
```

<br>

### ⌨️ 문제 풀이

1.  앞에서부터 차례로 더해 나가는 **반복**으로 구했다.

    ```py
    arr = [0, 1, 1]
    for i in range(3, n + 1):
        arr.append(arr[i - 2] + arr[i - 1])
    ```

2.  인덱스를 1부터 쓰기 위해 리스트 앞에 0을 하나 넣어 두었다.

3.  재귀로 쓰면 같은 값을 여러 번 계산해 매우 느려진다.
    **반복이나 메모이제이션**이 필요하다.

4.  결과가 수백 자리까지 커지지만 파이썬은 그대로 다룬다.

5.  앞 두 값만 들고 다니면 리스트 없이도 구할 수 있다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

arr = [0, 1, 1]
n = int(stdin.readline())
for i in range(3, n + 1):
    arr.append(arr[i - 2] + arr[i - 1])

print(arr[n])
```

<br>

### 💾 느낀점

피보나치는 재귀로 짜면 바로 느려지는 대표적인 예라, 반복으로 쓰는 습관을 들이기 좋은 문제다.
값이 수백 자리가 되어도 파이썬에서는 자료형을 신경 쓰지 않아도 된다는 점은 늘 편하다.
