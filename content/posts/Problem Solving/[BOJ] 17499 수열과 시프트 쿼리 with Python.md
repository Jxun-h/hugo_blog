---
author: ["Jxun-h"]
title: "[BOJ] 17499 수열과 시프트 쿼리 with Python"
date: "2026-12-10 09:55:25+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "구현", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/17499" target="_blank">BOJ 17499 수열과 시프트 쿼리</a>

<br>

### 💡 조건

1.  길이 N인 정수 수열과 쿼리 Q개가 주어진다.

2.  `1 i x` 는 **i번째 원소에 x를 더한다.**

3.  `2 s` 는 수열을 **오른쪽으로 s칸**, `3 s` 는 **왼쪽으로 s칸** 시프트한다.

4.  모든 쿼리를 수행한 뒤의 수열을 출력한다.

5.  **구현 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
5 4
1 2 3 4 5
1 1 4
2 3
1 2 2
3 1
```

#### 실행결과 1

```py
6 5 5 2 3 
```

<br>

### ⌨️ 문제 풀이

1.  시프트를 실제로 수행하면 쿼리마다 N번 옮겨야 해서 느리다.
    대신 **시작 위치만 기억**해 두고 배열은 그대로 두었다.

    ```py
    shift = 0
    ```

2.  왼쪽 시프트는 시작 위치를 뒤로 미는 것과 같으므로 `shift` 에 더한다.

3.  오른쪽 시프트는 반대 방향이므로 `n - s` 만큼 더해 같은 효과를 낸다.

    ```py
    shift = (shift + n - query[1]) % n
    ```

4.  값을 더하는 쿼리는 **지금 시작 위치를 반영한 자리**에 더해야 한다.

    ```py
    arr[(i + shift) % n] += x
    ```

5.  마지막에 출력할 때도 시작 위치부터 한 바퀴 돌며 찍는다.

6.  이렇게 하면 시프트 쿼리가 몇 번 오든 **상수 시간**으로 끝난다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

n, q = map(int, stdin.readline().rstrip().split())
arr = list(map(int, stdin.readline().split()))
shift = 0

for _ in range(q):
    query = list(map(int, stdin.readline().split()))

    if query[0] == 1:
        i, x = query[1] - 1, query[2]
        arr[(i + shift) % n] += x

    elif query[0] == 3:
        shift = (shift + query[1]) % n

    elif query[0] == 2:
        shift = (shift + n - query[1]) % n


for i in range(n):
    print(arr[(shift + i) % n], end=' ')
```

<br>

### 💾 느낀점

배열을 실제로 돌리지 않고 시작 위치만 들고 가는 방식은 원형 큐에서 자주 쓰는 방법인데, 여기서도 그대로 통했다.
더하는 쿼리의 인덱스에도 같은 보정을 해 줘야 한다는 점만 놓치지 않으면 되는 문제였다.
