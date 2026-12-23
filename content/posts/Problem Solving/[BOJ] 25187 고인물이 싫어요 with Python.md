---
author: ["Jxun-h"]
title: "[BOJ] 25187 고인물이 싫어요 with Python"
date: "2026-12-23 11:15:00+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "그래프 이론", "그래프 탐색", "분리 집합", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/25187" target="_blank">BOJ 25187 고인물이 싫어요</a>

<br>

### 💡 조건

1.  물탱크의 수 **N** (1 ≤ N ≤ 100,000), 파이프의 수 **M** (0 ≤ M ≤ 200,000), 방문 횟수 **Q** (1 ≤ Q ≤ 100,000)가 주어진다.

2.  각 물탱크에는 청정수(`1`) 또는 고인물(`0`)이 들어 있으며, M개의 양방향 파이프로 서로 연결되어 있다. 같은 두 물탱크를 잇는 파이프가 여러 개 존재할 수도 있다.

3.  각 방문 쿼리 **K**마다 K번 물탱크와 파이프로 이동 가능한 모든 물탱크(자기 자신 포함) 중 **청정수 물탱크의 수가 고인물 물탱크의 수보다 더 많으면 `1`**, 그렇지 않으면 `0` 을 출력한다.

4.  **자료구조, 그래프 탐색, 분리 집합 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
5 3 3
1 0 1 1 0
1 2
3 4
4 5
1
5
4
```

#### 실행결과 1

```py
0
1
1
```

#### 예제 2

```py
5 5 3
1 0 1 1 0
1 2
1 3
1 4
2 3
3 4
1
5
4
```

#### 실행결과 2

```py
1
0
1
```

<br>

### ⌨️ 문제 풀이

1.  파이프로 연결된 물탱크들은 하나의 연결 요소로 묶어 관리할 수 있으므로, 경로 압축을 적용한 **유니온-파인드(`find_parent`, `union_parent`)**로 M개의 파이프 연결을 모두 병합한다.

2.  모든 파이프를 합친 뒤 1번부터 N번 물탱크를 한 번 순회하며 각 물탱크가 속한 집합의 루트(`root = find_parent(parent, i)`)에 **청정수(`1`)면 `+1`, 고인물(`0`)이면 `-1`**을 `water_check[root]` 에 누적한다.

    ```py
    for i in range(1, n + 1):
        root = find_parent(parent, i)
        if waters[i] == 1:
            water_check[root] += 1
        else:
            water_check[root] -= 1
    ```

3.  이후 각 쿼리 `k` 마다 해당 집합의 루트 `root` 를 찾아 `water_check[root] > 0` 이면 `"1"`, 아니면 `"0"` 을 결과 리스트 `out` 에 담아 한 번에 출력한다.  
    `N, Q` 가 최대 `100,000` 이므로 `sys.stdin.readline`, `sys.setrecursionlimit(10**6)`, `sys.stdout.write` 를 사용해 시간과 재귀 한도를 안정적으로 확보했다.

<br>

### 🖥 소스 코드

```py
import sys

sys.setrecursionlimit(10**6)
input = sys.stdin.readline

n, m, q = map(int, input().split())
parent = [x for x in range(n + 1)]
waters = [-1] + list(map(int, input().split()))
water_check = [0] * (n + 1)


def find_parent(parent, x):
    if parent[x] != x:
        parent[x] = find_parent(parent, parent[x])
    return parent[x]


def union_parent(parent, a, b):
    a = find_parent(parent, a)
    b = find_parent(parent, b)
    if a < b:
        parent[b] = a
    elif a > b:
        parent[a] = b


for _ in range(m):
    a, b = map(int, input().split())
    union_parent(parent, a, b)

for i in range(1, n + 1):
    root = find_parent(parent, i)
    if waters[i] == 1:
        water_check[root] += 1
    else:
        water_check[root] -= 1

out = []
for _ in range(q):
    k = int(input())
    root = find_parent(parent, k)
    out.append("1" if water_check[root] > 0 else "0")

sys.stdout.write("\n".join(out) + "\n")
```

<br>

### 💾 느낀점

연결 요소마다 청정수 개수와 고인물 개수를 따로 저장할 필요 없이, 루트 노드에 `+1` / `-1` 로 부호 합만 누적해 두고 `water_check[root] > 0` 여부만 판별하니 구현이 매우 깔끔해졌다.
쿼리가 최대 10만 개이므로 매 쿼리마다 탐색하지 않고 유니온-파인드로 미리 연결 요소별 값을 전처리해 `O(α(N))` 에 응답하는 것이 핵심이었다.
