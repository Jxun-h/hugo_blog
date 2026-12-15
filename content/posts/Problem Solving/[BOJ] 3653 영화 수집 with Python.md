---
author: ["Jxun-h"]
title: "[BOJ] 3653 영화 수집 with Python"
date: "2026-12-15 21:56:35+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "세그먼트 트리", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/3653" target="_blank">BOJ 3653 영화 수집</a>

<br>

### 💡 조건

1.  DVD가 쌓여 있고, 영화를 볼 때마다 그 DVD **위에 몇 장이 있었는지** 출력한다.

2.  본 DVD는 **맨 위**로 옮긴다.

3.  테스트 케이스가 여러 개 주어진다.

4.  **세그먼트 트리 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
2
3 3
3 1 1
5 3
4 4 5
```

#### 실행결과 1

```py
2 1 0 
3 0 4 
```

<br>

### ⌨️ 문제 풀이

1.  DVD를 꺼내 맨 위로 올리는 동작을, **배열의 앞쪽에 빈 자리를 미리 두는** 방식으로 처리한다.

2.  배열 길이를 `N + M` 으로 잡고, 처음에는 뒤쪽 N칸에 DVD를 놓는다.
    위로 올릴 때마다 **앞쪽 빈 자리를 하나씩 채워 간다.**

3.  어떤 DVD 위에 있는 장수는 **그 위치보다 앞에 있는 1의 개수**이므로 구간 합이다.

4.  구간 합과 값 변경이 섞이므로 **세그먼트 트리**를 쓴다.

    ```py
    def update(l, r, node, IDX, DIFF):
        segment_tree[node] += DIFF
    ```

5.  DVD를 옮길 때는 **원래 자리를 0으로, 새 자리를 1로** 바꾼다.

6.  각 DVD의 현재 위치를 따로 기록해 두어야 바로 찾을 수 있다.

<br>

### 🖥 소스 코드

```py
import sys
from math import ceil, log
input = lambda: sys.stdin.readline().rstrip()

def mid(l, r):
    return (l+r) // 2

def init(l, r, node):
    if l == r:
        segment_tree[node] = arr[l]
        return
    init(l, mid(l,r), node*2)
    init(mid(l,r)+1, r, node*2+1)
    segment_tree[node] = segment_tree[node*2] + segment_tree[node*2+1]

def update(l, r, node, IDX, DIFF):
    if not (l <= IDX <= r):
        return
    segment_tree[node] += DIFF
    if l == r:
        return
    update(l, mid(l,r), node*2, IDX, DIFF)
    update(mid(l,r)+1, r, node*2+1, IDX, DIFF)

def interval_sum(l, r, node, LEFT, RIGHT):
    if r < LEFT or RIGHT < l:
        return 0
    if LEFT <= l and r <= RIGHT:
        return segment_tree[node]
    lsum = interval_sum(l, mid(l,r), node*2, LEFT, RIGHT)
    rsum = interval_sum(mid(l,r)+1, r, node*2+1, LEFT, RIGHT)
    return lsum + rsum

T = int(input())
for _ in range(T):
    n, m = map(int, input().split())
    
    segment_tree = [0] * (2**ceil(log(m+n, 2)+1))
    arr = [0]*m + [1]*n
    pos = [0] + [i+m for i in range(n)] 
    init(0, m+n-1, 1)
    
    moves = list(map(int, input().split()))
    latest = m-1
    for i in moves:
        update(0, m+n-1, 1, pos[i], -1)
        print(interval_sum(0, m+n-1, 1, 0, pos[i]-1), end=' ')
        pos[i] = latest
        latest -= 1
        update(0, m+n-1, 1, pos[i], +1)
    print()
```

<br>

### 💾 느낀점

"맨 위로 옮긴다"를 앞쪽 빈 자리를 쓰는 방식으로 바꾸는 발상이 이 문제의 핵심이었다.
그렇게 두면 위에 있는 개수가 구간 합이 되어, 익숙한 세그먼트 트리 문제로 바뀐다.
