---
author: ["Jxun-h"]
title: "[BOJ] 13144 List of Unique Numbers with Python"
date: "2026-12-15 22:22:15+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "투 포인터", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/13144" target="_blank">BOJ 13144 List of Unique Numbers</a>

<br>

### 💡 조건

1.  길이 N인 수열에서, **같은 수가 두 번 나오지 않는 연속 구간**의 개수를 구한다.

2.  길이가 1 이상인 구간을 모두 센다.

3.  N은 100,000 이하다.

4.  **투 포인터 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
5
1 2 3 4 5
```

#### 실행결과 1

```py
15
```

#### 예제 2

```py
5
1 2 3 1 2
```

#### 실행결과 2

```py
12
```

#### 예제 3

```py
5
1 1 1 1 1
```

#### 실행결과 3

```py
5
```

<br>

### ⌨️ 문제 풀이

1.  오른쪽 끝을 하나씩 옮기며, **중복이 생기면 왼쪽 끝을 당긴다.**

    ```py
    visited[arr[r]] += 1
    while l < r and visited[arr[r]] != 1:
        visited[arr[l]] -= 1
        l += 1
    ```

2.  오른쪽 끝이 r일 때 가능한 구간은 **왼쪽 끝이 l부터 r까지**이므로 `r - l + 1` 개다.

    ```py
    ans += (r - l + 1)
    ```

3.  각 수가 몇 번 나왔는지 배열로 세어 두면 중복 판정이 상수 시간이다.

4.  두 포인터가 각각 한 방향으로만 가므로 한 번 훑는 것으로 끝난다.

5.  모든 구간을 확인하면 제곱이라 100억이 되는데, 이 방식은 10만 번이면 된다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

n = int(stdin.readline())
arr = list(map(int, stdin.readline().split()))
visited = [0 for _ in range(100001)]

l, ans = 0, 0
for r in range(n):
    visited[arr[r]] += 1
    while l < r and visited[arr[r]] != 1:
        visited[arr[l]] -= 1
        l += 1

    ans += (r - l + 1)
print(ans)
```

<br>

### 💾 느낀점

"오른쪽 끝마다 가능한 왼쪽 끝의 개수를 더한다"는 셈법이 투 포인터 문제의 공통된 틀이다.
중복이 생기면 왼쪽을 당긴다는 규칙 하나로 조건이 유지된다는 점이 깔끔했다.
