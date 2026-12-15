---
author: ["Jxun-h"]
title: "[BOJ] 20053 최소, 최대 2 with Python"
date: "2026-12-10 10:10:15+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "구현", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/20053" target="_blank">BOJ 20053 최소, 최대 2</a>

<br>

### 💡 조건

1.  테스트 케이스의 개수 T가 주어진다. (1 ≤ T ≤ 10)

2.  각 테스트 케이스는 정수의 개수 N과, N개의 정수로 이루어진다. (1 ≤ N ≤ 1,000,000)

3.  각 테스트 케이스마다 **최솟값과 최댓값**을 공백으로 구분해 출력한다.

4.  **구현 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
3
5
20 28 22 25 21
5
30 21 17 25 29
5
20 10 35 30 7
```

#### 실행결과 1

```py
20 28
17 30
7 35
```

<br>

### ⌨️ 문제 풀이

1.  한 줄을 읽어 `min` 과 `max` 를 각각 구하면 된다.

    ```py
    arr = list(map(int, stdin.readline().split()))
    print(min(arr), max(arr))
    ```

2.  두 번 훑지만 N이 100만이어도 내장 함수라 충분히 빠르다.

3.  입력량이 많으므로 `stdin.readline` 으로 받는 것이 중요하다.

4.  개수 N은 읽어 두기만 하고 쓰지 않는다. `split()` 이 알아서 맞춰 준다.

5.  한 번만 훑고 싶다면 반복하면서 두 값을 같이 갱신하면 되지만, 이 범위에서는 차이가 없다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

for step in range(int(stdin.readline().rstrip())):
    n = int(stdin.readline().rstrip())
    arr = list(map(int, stdin.readline().split()))
    print(min(arr), max(arr))
```

<br>

### 💾 느낀점

입력이 큰 문제라 읽는 방법만 신경 쓰면 되는 문제였다.
최솟값과 최댓값을 각각 구하는 것이 두 번 훑는 일이지만, 내장 함수 쪽이 직접 반복하는 것보다 빨랐다.
