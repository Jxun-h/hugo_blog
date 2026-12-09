---
author: ["Jxun-h"]
title: "[BOJ] 11580 Footprint with Python"
date: "2026-12-09 17:05:25+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "구현", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/11580" target="_blank">BOJ 11580 Footprint</a>

<br>

### 💡 조건

1.  명령의 길이 L과, `E`·`W`·`S`·`N` 으로만 이루어진 명령 문자열이 주어진다. (1 ≤ L ≤ 1,000)

2.  원점에서 시작해 명령대로 한 칸씩 이동하며 **발자국을 남긴다.**

3.  **원점에도 이미 발자국이 찍혀 있고**, 같은 좌표를 다시 밟으면 발자국이 겹친다.

4.  좌표평면에 찍힌 **서로 다른 발자국의 수**를 출력한다.

5.  **구현 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
8
SENWWSEN
```

#### 실행결과 1

```py
6
```

<br>

### ⌨️ 문제 풀이

1.  겹치는 좌표를 하나로 세야 하므로 **집합(set)** 에 방문한 좌표를 넣었다.

2.  방향 문자를 번호로 바꾸는 표와 이동량 배열을 짝지어 두면 분기 없이 좌표를 갱신할 수 있다.

    ```py
    d = {'E': 0, 'W': 1, 'S': 2, 'N': 3}
    dx, dy = [0, 0, 1, -1], [1, -1, 0, 0]
    ```

3.  시작 전에 **원점을 먼저 넣어 두는 것**이 중요하다. 문제에서 원점에 이미 발자국이 있다고 했기 때문이다.

4.  명령을 한 글자씩 보며 좌표를 옮기고 그때마다 집합에 넣는다.

    ```py
    for s in stdin.readline().rstrip():
        pos[0], pos[1] = pos[0] + dx[d[s]], pos[1] + dy[d[s]]
        visited.add((pos[0], pos[1]))
    ```

5.  좌표를 리스트로 들고 다니되 집합에는 **튜플로 바꿔** 넣는다. 리스트는 집합에 들어갈 수 없다.

6.  마지막에 집합의 크기가 그대로 답이 된다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

n = int(stdin.readline())
d = {'E': 0, 'W': 1, 'S': 2, 'N': 3}
dx, dy = [0, 0, 1, -1], [1, -1, 0, 0]
visited = set()
pos = [0, 0]
visited.add(tuple(pos))

for s in stdin.readline().rstrip():
    pos[0], pos[1] = pos[0] + dx[d[s]], pos[1] + dy[d[s]]
    visited.add((pos[0], pos[1]))

print(len(visited))
```

<br>

### 💾 느낀점

좌표를 세는 문제에서 중복을 지우는 가장 쉬운 방법이 집합이라는 걸 다시 확인했다.
명령 길이가 1,000까지라 좌표 범위도 좁아, 집합 하나로 충분한 문제였다.
