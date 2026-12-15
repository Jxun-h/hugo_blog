---
author: ["Jxun-h"]
title: "[BOJ] 17286 유미 with Python"
date: "2026-12-15 22:30:25+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "브루트포스", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/17286" target="_blank">BOJ 17286 유미</a>

<br>

### 💡 조건

1.  고양이와 **세 사람**의 좌표가 주어진다.

2.  고양이가 세 사람을 **모두 방문하는 최단 거리**를 구한다.

3.  거리는 좌표 사이의 거리다.

4.  **브루트포스 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
0 0
1 0
2 0
4 0
```

#### 실행결과 1

```py
4
```

<br>

### ⌨️ 문제 풀이

1.  사람이 셋뿐이라 방문 순서가 **6가지**밖에 없다. 전부 해 보면 된다.

2.  제출한 코드는 재귀로 방문하지 않은 사람을 골라 가며 거리를 더한다.

    ```py
    def solve(now, cnt, res):
        if cnt == 3:
            ans = min(ans, res)
    ```

3.  세 명을 모두 방문하면 그때까지의 거리를 최솟값과 비교한다.

4.  `itertools.permutations` 로 순서를 만들어 더해도 같다.

5.  거리가 실수가 될 수 있는데, 출력 조건에 맞춰 처리하면 된다.

<br>

### 🖥 소스 코드

```py
from sys import stdin


yumi = tuple(map(int, stdin.readline().split()))
arr = []
for i in range(3):
    pos = tuple(map(int, stdin.readline().split()))
    arr.append(pos)

arr.sort()
ans = int(1e9)
visited = set()


def solve(now, cnt, res):
    if cnt == 3:
        global ans
        ans = min(ans, res)
        return

    now_x, now_y = now
    for pos in arr:
        if pos not in visited:
            nx, ny = pos
            temp = res + (((now_x - nx) ** 2 + (now_y - ny) ** 2) ** 0.5)
            visited.add(pos)
            solve(pos, cnt + 1, temp)
            visited.discard(pos)


solve(yumi, 0, 0)
print(int(ans))
```

<br>

### 💾 느낀점

경우가 여섯 가지뿐이라 순서를 모두 시도하는 것이 가장 분명한 풀이였다.
방문 순서를 바꿔 가며 최솟값을 찾는 구조는 외판원 문제의 가장 작은 형태이기도 하다.
