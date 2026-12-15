---
author: ["Jxun-h"]
title: "[BOJ] 16562 친구비 with Python"
date: "2026-12-15 22:30:15+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "분리 집합", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/16562" target="_blank">BOJ 16562 친구비</a>

<br>

### 💡 조건

1.  학생 N명과 **친구 관계**가 주어지고, 학생마다 **친구비**가 있다.

2.  "친구의 친구는 친구"이므로, **한 덩어리에서 한 명에게만** 돈을 내면 된다.

3.  가진 돈 k로 모든 학생과 친구가 될 수 있으면 **최소 비용**을, 아니면 `Oh no` 를 출력한다.

4.  **분리 집합 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
5 3 20
10 10 20 20 30
1 3
2 4
5 4
```

#### 실행결과 1

```py
20
```

#### 예제 2

```py
5 3 10
10 10 20 20 30
1 3
2 4
5 4
```

#### 실행결과 2

```py
Oh no
```

<br>

### ⌨️ 문제 풀이

1.  친구 관계를 **유니온 파인드로 합쳐** 덩어리를 만든다.

2.  각 덩어리에서 **가장 싼 친구비 한 명**만 내면 되므로, 덩어리마다 최솟값을 고른다.

3.  덩어리별 최솟값의 합이 전체 비용이다.

4.  그 합이 k 이하면 출력하고, 넘으면 `Oh no` 를 출력한다.

5.  합칠 때 **번호가 작은 쪽을 대표로** 삼으면 대표를 모으기 쉽다.

6.  덩어리 수를 따로 세지 않아도, 대표별 최솟값만 모으면 된다.

<br>

### 🖥 소스 코드

```py
import sys


def find_parent(parent, x):
    if parent[x] != x:
        parent[x] = find_parent(parent, parent[x])
    return parent[x]


def union_parent(parent, a, b):
    a = find_parent(parent, a)
    b = find_parent(parent, b)
    
    if a < b:
        parent[b] = a
    else:
        parent[a] = b


n, m, k = map(int, sys.stdin.readline().split())
friends = list(map(int, sys.stdin.readline().split()))
parent = [i for i in range(n + 1)]

for _ in range(m):
    v, w = map(int, sys.stdin.readline().split())
    union_parent(parent, v, w)

answer = 0
visited = set()
for i in range(1, n + 1):
    if i not in visited:
        temp = [i]
        cost = friends[i - 1]
        for j in range(1, n + 1):
            if i != j:
                if find_parent(parent, i) == find_parent(parent, j):
                    temp.append(j)
                    cost = min(cost, friends[j - 1])
        visited.update(temp)
        answer += cost

if k >= answer:
    print(answer)
else:
    print("Oh no")
```

<br>

### 💾 느낀점

"친구의 친구는 친구"가 곧 연결 요소라는 점을 읽어 내면 평범한 유니온 파인드 문제가 된다.
덩어리마다 최솟값을 하나씩 고르는 부분이 이 문제에서 유일하게 더 붙은 조건이었다.
