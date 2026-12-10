---
author: ["Jxun-h"]
title: "[BOJ] 16204 카드 뽑기 with Python"
date: "2026-12-10 09:40:10+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "구현", "그리디", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/16204" target="_blank">BOJ 16204 카드 뽑기</a>

<br>

### 💡 조건

1.  카드 N개가 있고 그중 **M개의 앞면에는 O**, 나머지 N-M개의 앞면에는 X가 적혀 있다. (1 ≤ N ≤ 1,000,000)

2.  뒷면에는 **O를 K개, X를 N-K개** 적는다.

3.  앞면과 뒷면이 **같은 카드의 최대 개수**를 출력한다.

4.  **구현, 그리디 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
4 3 2
```

#### 실행결과 1

```py
3
```

#### 예제 2

```py
10 0 10
```

#### 실행결과 2

```py
0
```

#### 예제 3

```py
5 3 3
```

#### 실행결과 3

```py
5
```

#### 예제 4

```py
7 5 2
```

#### 실행결과 4

```py
4
```

<br>

### ⌨️ 문제 풀이

1.  앞면이 O인 카드에 뒷면 O를 붙이고, 앞면이 X인 카드에 뒷면 X를 붙이는 것이 최선이다.

2.  제출한 코드는 그 배치를 **배열로 직접 만들어** 맞는 개수를 세는 방식이다.
    앞면은 앞에서부터 M개를 O로, 뒷면은 앞에서부터 K개를 O로 둔다.

    ```py
    for x in range(m):
        forward[x] = True

    for y in range(n-1, k-1, -1):
        back[y] = False
    ```

3.  두 배열을 짝지어 같은 자리의 값이 같으면 센다.

4.  이렇게 두면 **앞쪽에서는 O끼리, 뒤쪽에서는 X끼리** 겹치므로 겹치는 수가 최대가 된다.

5.  식으로는 `min(M, K) + min(N-M, N-K)` 와 같다. 배열을 만들지 않아도 같은 값이 나온다.

6.  N이 100만까지라 배열 두 개를 만들어도 메모리에는 여유가 있다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

n, m, k = map(int, stdin.readline().split())
cnt = 0
forward = [False] * n
back = [True] * n

for x in range(m):
    forward[x] = True

for y in range(n-1, k-1, -1):
    back[y] = False

for a, b in zip(forward, back):
    if a == b:
        cnt += 1
        
print(cnt)
```

<br>

### 💾 느낀점

식 하나로 끝나는 문제인데 배치를 직접 만들어 세는 쪽으로 풀었다.
눈으로 확인하기엔 좋지만, 범위가 더 컸다면 식으로 접어야 했을 것이다.
