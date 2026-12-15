---
author: ["Jxun-h"]
title: "[BOJ] 1306 달려라 홍준 with Python"
date: "2026-12-15 21:18:25+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "세그먼트 트리", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/1306" target="_blank">BOJ 1306 달려라 홍준</a>

<br>

### 💡 조건

1.  길이 N인 코스에 광고판의 **빛의 세기**가 주어진다.

2.  시야가 M이면 현재 위치에서 **앞뒤로 M-1칸**까지 보인다.

3.  매초 보이는 광고판 중 **가장 강한 빛의 세기**를 차례로 출력한다.

4.  N은 1,000,000 이하다.

5.  **세그먼트 트리 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
5 2
1 1 1 3 2
```

#### 실행결과 1

```py
1 3 3
```

<br>

### ⌨️ 문제 풀이

1.  위치마다 **구간의 최댓값**을 구해야 하는데, 매번 구간을 훑으면 N × M이 되어 느리다.

2.  그래서 **세그먼트 트리**를 만들어 구간 최댓값을 로그 시간에 구한다.

3.  트리는 배열로 만든다. 리프에 값을 넣고 **부모는 두 자식의 최댓값**으로 채운다.

    ```py
    for i in range(x - 1, 0, -1):
        tree[i] = max(tree[i * 2], tree[i * 2 + 1])
    ```

4.  구간 최댓값은 **양 끝에서 위로 올라가며** 필요한 노드만 보는 방식으로 구했다.

    ```py
    if l % 2 == 1:
        res = tree[l] if res < tree[l] else res
    ```

5.  위치마다 구간은 `[i-(M-1), i+(M-1)]` 이고, 양 끝이 코스를 벗어나지 않는 위치만 출력한다.

6.  구간의 길이가 **항상 같으므로** 슬라이딩 윈도우(덱)로 더 간단히 풀 수도 있다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

n, m = map(int, stdin.readline().split())
arr = list(map(int, stdin.readline().split()))
tree = [0 for _ in range(n * 4)]
x = 1

while n > x:
    x *= 2

for i in range(n):
    tree[x + i] = arr[i]

for i in range(x - 1, 0, -1):
    tree[i] = max(tree[i * 2], tree[i * 2 + 1])


def get_max(l, r):
    l += x
    r += x
    res = -int(1e9)

    while l <= r:
        if l % 2 == 1:
            res = tree[l] if res < tree[l] else res

        if r % 2 == 0:
            res = tree[r] if res < tree[r] else res

        l = (l + 1) // 2
        r = (r - 1) // 2

    return res


ans = []
for i in range(m - 1, n - m + 1):
    l, r = i - (m - 1), i + (m - 1)
    ans.append(get_max(l, r))

print(*ans)
```

<br>

### 💾 느낀점

구간 최댓값을 빠르게 구하는 전형적인 문제라 세그먼트 트리를 쓰는 연습이 됐다.
다만 구간 길이가 고정이라는 점을 보면 덱으로 선형 시간에 끝낼 수 있어서, 자료구조 선택을 한 번 더 생각하게 됐다.
