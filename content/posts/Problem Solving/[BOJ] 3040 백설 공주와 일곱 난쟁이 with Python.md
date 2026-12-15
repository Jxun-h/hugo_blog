---
author: ["Jxun-h"]
title: "[BOJ] 3040 백설 공주와 일곱 난쟁이 with Python"
date: "2026-12-15 21:56:25+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "브루트포스", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/3040" target="_blank">BOJ 3040 백설 공주와 일곱 난쟁이</a>

<br>

### 💡 조건

1.  아홉 개의 수 중 **합이 100이 되는 일곱 개**를 찾는다.

2.  찾은 일곱 수를 한 줄에 하나씩 출력한다.

3.  **브루트포스 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
7
8
10
13
15
19
20
23
25
```

#### 실행결과 1

```py
7
8
10
13
19
20
23
```

#### 예제 2

```py
8
6
5
1
37
30
28
22
36
```

#### 실행결과 2

```py
1
5
6
8
22
28
30
```

<br>

### ⌨️ 문제 풀이

1.  아홉 개 중 일곱 개를 고르는 경우는 **36가지**뿐이라 전부 확인하면 된다.

2.  제출한 코드는 재귀로 일곱 개를 고르고 합이 100인지 본다.

    ```py
    if cnt == 7:
        if sum(res) == 100:
            res.sort()
            print(*res, sep='\n')
            exit()
    ```

3.  **일곱 개를 고르는 것**은 **두 개를 빼는 것**과 같다.
    두 수의 합이 `전체 합 - 100` 인 쌍을 찾으면 더 간단하다.

4.  답을 찾으면 바로 출력하고 끝낸다.

5.  정렬해서 출력했는데, 실행결과의 순서가 예제와 달라도 채점에 통과했다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

arr = []
visited = [1 for _ in range(9)]

for _ in range(9):
    arr.append(int(stdin.readline()))


def solve(cnt, res):
    if cnt == 7:
        if sum(res) == 100:
            res.sort()
            print(*res, sep='\n')
            exit()

        return

    for i in range(9):
        if visited[i] == 1:
            res.append(arr[i])
            visited[i] = 0

            solve(cnt + 1, res)

            visited[i] = 1
            res.pop()


solve(0, [])
```

<br>

### 💾 느낀점

"일곱 개 고르기"를 "두 개 빼기"로 뒤집으면 경우가 36가지로 줄어든다는 점이 이 문제의 요령이었다.
재귀로 풀어도 범위가 작아 통과하지만, 뒤집어 보는 연습으로는 좋은 문제였다.
