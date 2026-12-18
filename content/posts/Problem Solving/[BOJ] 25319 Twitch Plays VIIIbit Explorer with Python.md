---
author: ["Jxun-h"]
title: "[BOJ] 25319 Twitch Plays VIIIbit Explorer with Python"
date: "2026-12-18 10:57:25+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "구현", "그리디 알고리즘", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/25319" target="_blank">BOJ 25319 Twitch Plays VIIIbit Explorer</a>

<br>

### 💡 조건

1.  **N × M** 격자 던전(2 ≤ N, M ≤ 50)의 각 칸에 알파벳 소문자 아이템이 하나씩 놓여 있으며, 아이디 문자열 **S**가 주어진다.

2.  `(0, 0)` 에서 출발해 상하좌우 이동(`U, D, L, R`)과 줍기(`P`)로 **S 순서대로 아이템을 주워** 캐릭터를 최대한 많이 강화(`C`번)한 뒤, 아이템을 하나도 들지 않은 상태로 `(N-1, M-1)` 에 도착해야 한다.

3.  첫째 줄에 최대 강화 횟수 **C**와 행동 길이 **L**, 둘째 줄에 길이 **L**의 행동 문자열을 출력한다.

4.  **구현, 그리디 알고리즘 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
3 3 4
icp
cuc
pci
ucpc
```

#### 실행결과 1

```py
1 12
DRPDPLPURRPD
```

#### 예제 2

```py
2 4 3
maxi
imax
mai
```

#### 실행결과 2

```py
2 16
DRPRPLLPUPRPRRPD
```

<br>

### ⌨️ 문제 풀이

1.  아이디 `target` 에 각 문자가 몇 번 필요한지 `cnt` 딕셔너리에 세고, 던전 `graph` 를 순회하며 `target` 에 등장하는 문자의 총 개수(`cnt_graph`)와 좌표 목록(`xy`)을 기록한다.

2.  강화할 수 있는 최대 횟수 `ap` 는 필요한 모든 문자 `i` 에 대해 `cnt_graph[i] // cnt[i]` 의 최솟값이다.

    ```py
    ap = int(1e9)
    for i in cnt.keys():
        if ap > cnt_graph[i] // cnt[i]:
            ap = cnt_graph[i] // cnt[i]
    ```

3.  이동 횟수가 최소일 필요는 없으므로, `ap` 번 반복하며 `target` 의 각 문자 `item` 마다 `xy[item].pop()` 으로 좌표 `(nx, ny)` 를 하나 꺼내 이동한다.  
    현재 위치 `(x, y)` 에서 세로 차이 `vert = nx - x` 만큼 `'D'` 또는 `'U'`, 가로 차이 `hori = ny - y` 만큼 `'R'` 또는 `'L'` 을 붙이고 `'P'` 로 줍는다.

    ```py
    for i in range(ap):
        for item in target:
            nx, ny = xy[item].pop()
            ...
            ans += 'P'
            mv += abs(vert) + abs(hori) + 1
            x, y = nx, ny
    ```

4.  `ap` 번의 강화가 끝나면 들고 있는 아이템이 0개가 되므로, 마지막으로 `(x, y)` 에서 우측 하단 `(n - 1, m - 1)` 까지 `'D'` 와 `'R'` 로 이동해 `ap, mv` 와 `ans` 를 출력한다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

n, m, l = map(int, stdin.readline().split())
graph = []

for i in range(n):
    graph.append(list(stdin.readline().rstrip()))

target = list(stdin.readline().rstrip())

cnt, cnt_graph, xy = {}, {}, {}
for item in target:
    if item not in cnt:
        cnt[item] = 0
        cnt_graph[item] = 0
        xy[item] = []

    cnt[item] += 1

for x in range(n):
    for y in range(m):
        if graph[x][y] in cnt:
            cnt_graph[graph[x][y]] += 1
            xy[graph[x][y]].append((x, y))

ap = int(1e9)
for i in cnt.keys():
    if ap > cnt_graph[i] // cnt[i]:
        ap = cnt_graph[i] // cnt[i]

x, y, mv = 0, 0, 0
ans = ''

for i in range(ap):
    for item in target:
        nx, ny = xy[item].pop()

        vert = nx - x
        needs = 'D' if vert > 0 else 'U'
        for _ in range(abs(vert)):
            ans += needs

        hori = ny - y
        needs = 'R' if hori > 0 else 'L'
        for _ in range(abs(hori)):
            ans += needs

        ans += 'P'
        mv += abs(vert) + abs(hori) + 1
        x, y = nx, ny

nx, ny = n - 1, m - 1
vert = nx - x
for _ in range(abs(vert)):
    ans += "D"

hori = ny - y
for _ in range(abs(hori)):
    ans += 'R'

mv += abs(vert) + abs(hori)
print(ap, mv)
print(ans)
```

<br>

### 💾 느낀점

최단 경로를 요구하지 않고 100만 회 이내의 유효한 경로 아무거나 출력하면 된다는 조건 덕분에, 문자별 좌표 스택에서 하나씩 꺼내 맨해튼 거리로 직진하는 방식이 통했다.
강화 횟수를 먼저 문자별 몫의 최솟값으로 확정해 두니 남은 아이템 때문에 포탈이 막힐 걱정도 없어졌다.
