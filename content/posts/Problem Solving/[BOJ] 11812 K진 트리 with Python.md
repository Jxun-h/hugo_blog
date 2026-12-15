---
author: ["Jxun-h"]
title: "[BOJ] 11812 K진 트리 with Python"
date: "2026-12-15 19:16:05+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "수학", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/11812" target="_blank">BOJ 11812 K진 트리</a>

<br>

### 💡 조건

1.  노드 N개로 이루어진 **K진 트리**가 있다. 깊이를 왼쪽부터 차례로 채운다.

2.  두 노드 x, y 사이의 **거리**를 구한다.

3.  질의가 여러 개 주어진다.

4.  **수학 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
7 2 3
1 2
2 1
4 7
```

#### 실행결과 1

```py
1
1
4
```

#### 예제 2

```py
9 3 3
8 9
5 7
8 4
```

#### 실행결과 2

```py
2
2
3
```

<br>

### ⌨️ 문제 풀이

1.  트리를 직접 만들지 않아도 **번호만으로 부모를 구할 수 있다.**
    노드 번호가 v일 때 부모는 `(v + K - 2) // K` 다.

2.  두 노드 중 **번호가 큰 쪽을 부모로 올리기를 반복**하면 둘이 만난다.
    올린 횟수의 합이 거리다.

    ```py
    while l > h:
        cnt += 1
        l = (l + k - 2) // k
    ```

3.  번호가 큰 쪽이 더 깊은 곳에 있으므로, 큰 쪽을 올리면 항상 가까워진다.

4.  **K가 1이면** 트리가 한 줄이라 거리는 번호 차이와 같다. 따로 처리했다.
    이 경우를 빼지 않으면 부모 식이 자기 자신을 가리켜 무한히 돈다.

5.  깊이가 로그에 비례하므로 질의마다 올리는 횟수가 적다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

n, k, q = map(int, stdin.readline().split())

for i in range(q):
    l, h = map(int, stdin.readline().split())
    if k == 1:
        print(abs(l - h))
        continue

    cnt = 0
    while l != h:
        while l > h:
            cnt += 1
            l = (l + k - 2) // k

        while h > l:
            cnt += 1
            h = (h + k - 2) // k

    print(cnt)
```

<br>

### 💾 느낀점

트리를 만들지 않고 번호 계산만으로 부모를 찾는 방식이라 메모리가 전혀 들지 않았다.
K가 1인 경우를 빼놓으면 반복이 끝나지 않는데, 그런 경계는 식을 세운 뒤 한 번 대입해 봐야 보인다.
