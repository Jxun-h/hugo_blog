---
author: ["Jxun-h"]
title: "[BOJ] 2501 약수 구하기 with Python"
date: "2026-12-15 20:21:15+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "수학", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/2501" target="_blank">BOJ 2501 약수 구하기</a>

<br>

### 💡 조건

1.  자연수 N의 약수를 **작은 것부터** 나열했을 때 **K번째 약수**를 출력한다.

2.  약수가 K개보다 적으면 **0** 을 출력한다.

3.  **수학 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
6 3
```

#### 실행결과 1

```py
3
```

#### 예제 2

```py
25 4
```

#### 실행결과 2

```py
0
```

#### 예제 3

```py
2735 1
```

#### 실행결과 3

```py
1
```

<br>

### ⌨️ 문제 풀이

1.  1부터 N까지 보며 나누어떨어지는 수를 차례로 모은다.
    **작은 것부터 보므로 모은 순서가 곧 정렬된 순서**다.

    ```py
    for x in range(1, a+1):
        if a % x == 0:
            arr.append(x)
        if len(arr) == b:
            break
    ```

2.  K개를 채우면 더 볼 필요가 없으므로 바로 멈춘다.

3.  끝까지 봐도 K개가 안 되면 0을 출력한다.

4.  N이 크면 제곱근까지만 보고 짝으로 모은 뒤 정렬하는 방법을 쓴다.
    이 문제는 N이 작아 그대로 훑어도 된다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

a, b = map(int, stdin.readline().rstrip().split())
arr = []

for x in range(1, a+1):
    if a % x == 0:
        arr.append(x)

    if len(arr) == b:
        break

if len(arr) < b:
    print(0)

else:
    print(arr[b-1])
```

<br>

### 💾 느낀점

약수를 작은 것부터 모으면 정렬이 필요 없다는 점이 코드를 단순하게 만들었다.
K개를 채우자마자 멈추는 처리도 간단하지만 확실히 도움이 되는 부분이었다.
