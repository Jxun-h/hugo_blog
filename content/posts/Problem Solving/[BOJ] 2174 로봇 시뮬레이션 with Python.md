---
author: ["Jxun-h"]
title: "[BOJ] 2174 로봇 시뮬레이션 with Python"
date: "2026-12-15 21:45:30+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "시뮬레이션", "구현", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/2174" target="_blank">BOJ 2174 로봇 시뮬레이션</a>

<br>

### 💡 조건

1.  A × B 크기의 땅에 로봇 N개가 있고, 각 로봇은 **NEWS 중 한 방향**을 보고 있다.

2.  명령은 **왼쪽 회전(L)**, **오른쪽 회전(R)**, **한 칸 전진(F)** 세 가지다.

3.  벽에 부딪히거나 다른 로봇과 충돌하면 그 사실을 출력하고 멈춘다.

4.  문제가 없으면 `OK` 를 출력한다.

5.  **시뮬레이션, 구현 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
5 4
2 2
1 1 E
5 4 W
1 F 7
2 F 7
```

#### 실행결과 1

```py
Robot 1 crashes into the wall
```

<br>

### ⌨️ 문제 풀이

1.  명령을 **순서대로 그대로 수행**하면 된다. 생각보다 조건이 많아 정리가 먼저다.

2.  방향을 **N·E·S·W 순서**로 번호를 매기면, 오른쪽 회전은 +1, 왼쪽 회전은 -1이다.
    4로 나눈 나머지를 쓰면 순환이 처리된다.

    ```py
    NESW_dic = {'N': 0, 'E': 1, 'S': 2, 'W': 3}
    ```

3.  입력 좌표는 **왼쪽 아래가 기준**인데 배열은 왼쪽 위가 기준이라, 행을 뒤집어 맞췄다.

    ```py
    r, c = B - int(y), int(x) - 1
    ```

4.  전진할 때 **땅을 벗어나면 벽 충돌**, 그 자리에 다른 로봇이 있으면 **로봇 충돌**이다.
    두 경우를 구분해 출력한다.

5.  충돌이 일어나면 **그 즉시 멈춘다.** 뒤 명령은 수행하지 않는다.

6.  좌표 변환과 방향 번호를 처음에 정확히 정해 두는 것이 이 문제의 절반이다.

<br>

### 🖥 소스 코드

```py
A, B = map(int, input().split())
N, M = map(int, input().split())

brd = [[0] * A for _ in range(B)]

NESW_dic = {
    'N': 0,
    'E': 1,
    'S': 2,
    'W': 3,
}

NESW_list = [
    [-1, 0],
    [0, 1],
    [1, 0],
    [0, -1]
]

robots = []
for i in range(N):
    x, y, d = input().split()
    r, c = B - int(y), int(x) - 1
    robots.append([r, c, NESW_dic[d]])
    brd[r][c] = i+1

flag = False
for i in range(M):
    robot, instruction, loop = input().split()
    robot = int(robot)
    loop = int(loop)

    r, c, d = robots[robot-1]
    if instruction == 'L' or instruction == 'R':
        new_d = (d + loop) % 4
        if loop % 2:
            if instruction == 'L':
                new_d = (new_d + 2) % 4
        robots[robot-1] = [r, c, new_d]
    else:
        dr, dc = NESW_list[d]
        for j in range(1, loop+1):

            if 0 <= r + dr < B and 0 <= c + dc < A:
                if brd[r+dr][c+dc]:
                    flag = True
                    print(f'Robot {brd[r][c]} crashes into robot {brd[r + dr][c + dc]}')
                    break
                else:
                    brd[r][c] = 0
                    r, c = r + dr, c + dc
                    brd[r][c] = robot
                    robots[robot-1] = [r, c, d]
            else:
                flag = True
                print(f'Robot {brd[r][c]} crashes into the wall')
                break
    if flag:
        break

if not flag:
    print('OK')
```

<br>

### 💾 느낀점

명령이 세 가지뿐인데도 좌표계가 뒤집혀 있어 변환에서 한 번 막혔다.
시뮬레이션 문제는 규칙을 코드로 옮기기 전에 좌표와 방향을 표로 정리해 두는 편이 결국 빠르다.
