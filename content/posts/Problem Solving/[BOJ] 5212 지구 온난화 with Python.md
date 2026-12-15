---
author: ["Jxun-h"]
title: "[BOJ] 5212 지구 온난화 with Python"
date: "2026-12-15 18:22:35+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "구현", "시뮬레이션", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/5212" target="_blank">BOJ 5212 지구 온난화</a>

<br>

### 💡 조건

1.  R × C 지도에서 `X` 는 땅, `.` 는 바다다.

2.  **바다와 세 면 이상 접한 땅**은 물에 잠겨 바다가 된다. 지도 바깥도 바다로 본다.

3.  잠긴 뒤의 지도를 출력하되, **땅이 있는 부분만 잘라서** 출력한다.

4.  **구현, 시뮬레이션 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
5 3
...
.X.
.X.
.X.
...
```

#### 실행결과 1

```py
X
```

#### 예제 2

```py
3 10
..........
..XXX.XXX.
XXX.......
```

#### 실행결과 2

```py
.XX...X
XX.....
```

<br>

### ⌨️ 문제 풀이

1.  지도 바깥도 바다이므로, 가장자리에 **바다 한 겹을 덧대어** 두면 경계를 따로 처리하지 않아도 된다.

    ```py
    MAP = [['.' for _ in range(C + 2)] for _ in range(R + 2)]
    ```

2.  땅마다 네 방향을 보고 바다인 칸을 센다. 셋 이상이면 잠긴다.

3.  **판단을 모두 끝낸 뒤에 한꺼번에 지운다.**
    확인하면서 바로 지우면 방금 잠긴 칸 때문에 옆 칸까지 연달아 잠겨 버린다.

    ```py
    del_coord.append([x, y])
    ...
    MAP[x][y] = '.'
    ```

4.  출력은 땅이 남아 있는 **가장 바깥 행과 열의 범위**를 찾아 그 사각형만 찍는다.

5.  행 범위는 `'X' in MAP[row]` 로 거르고, 그 행 안에서 X의 최소·최대 열을 모아 열 범위를 구했다.

<br>

### 🖥 소스 코드

```py
import sys
input = sys.stdin.readline


# 좌표 탐색
def traversal(x, y, MAP):
    dx = [1, -1, 0, 0]
    dy = [0, 0, 1, -1]
    count = 0  # 바다로 둘러 쌓여 있는지 확인
    for i in range(4):
        nx = x + dx[i]
        ny = y + dy[i]
        if 0 <= nx <= R + 1 and 0 <= ny <= C + 1 and MAP[nx][ny] == '.':
            count += 1
    return count


R, C = map(int, input().split())
MAP = [['.' for _ in range(C + 2)] for _ in range(R + 2)]
coord = []  # 좌표 저장
for r in range(1, R + 1):
    temp = input().strip()
    for c in range(1, C + 1):
        MAP[r][c] = temp[c - 1]
        if temp[c - 1] == 'X':
            coord.append([r, c])

# 50년뒤 사라지는지 검사 시작
del_coord = []
for c in coord:
    x = c[0]
    y = c[1]
    if traversal(x, y, MAP) >= 3:
        del_coord.append([x, y])

# 지우기
for c in del_coord:
    x = c[0]
    y = c[1]
    MAP[x][y] = '.'

# 출력할 X, Y 시작, 종료 좌표 찾기
start_x = C + 1
end_x = 0
start_y = R + 1
end_y = 0

for row in range(len(MAP)):
    if 'X' not in MAP[row]:
        continue
    else:
        start_y = min(start_y, row)
        end_y = max(end_y, row)
        for col in range(len(MAP[row])):
            if MAP[row][col] == 'X':
                start_x = min(start_x, col)
                end_x = max(end_x, col)

for row in range(start_y, end_y + 1):
    for col in range(start_x, end_x + 1):
        print(MAP[row][col], end='')
    print()
```

<br>

### 💾 느낀점

동시에 일어나는 변화를 다루는 문제라, 판단과 적용을 나누지 않으면 결과가 달라진다.
지도 바깥을 바다로 한 겹 덧대는 처리는 격자 문제에서 매번 조건문을 줄여 줘서 습관처럼 쓰게 된다.
