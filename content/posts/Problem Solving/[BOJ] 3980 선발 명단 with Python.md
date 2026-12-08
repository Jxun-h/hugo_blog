---
author: ["Jxun-h"]
title: "[BOJ] 3980 선발 명단 with Python"
date: "2026-12-08 09:11:00+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "백트래킹", "브루트포스", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/3980" target="_blank">BOJ 3980 선발 명단</a>

<br>

### 💡 조건

1.  결승전에 뛸 **선발 선수 11명**은 골라두었지만 어떤 선수를 어느 포지션에 배치할지 결정하지 못했다.

2.  11명의 선수가 각각의 포지션에서의 능력을 **0부터 100까지의 정수**로 수치화 했다.  
    **0은 그 선수가 그 포지션에 적합하지 않다**는 뜻이다.

3.  **모든 포지션에 선수를 배치**해야 하고, 각 선수는 능력치가 0인 포지션에 배치될 수 없다.

4.  입력은 여러 개의 테스트 케이스로 이루어져 있고 첫째 줄에 테스트 케이스의 개수 C가 주어진다.

5.  각각의 케이스는 11줄로 이루어져 있고, i번 줄의 j번째 수는 **i번 선수가 j번 포지션에서 뛸 때의 능력**이다.

6.  **모든 선수에게 적합한 포지션의 수는 최대 5개**이다.

7.  각 테스트 케이스마다 **능력치의 합의 최댓값**을 출력한다.

8.  **백트래킹, 브루트포스 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
1
100 0 0 0 0 0 0 0 0 0 0
0 80 70 70 60 0 0 0 0 0 0
0 40 90 90 40 0 0 0 0 0 0
0 40 85 85 33 0 0 0 0 0 0
0 70 60 60 85 0 0 0 0 0 0
0 0 0 0 0 95 70 60 60 0 0
0 45 0 0 0 80 90 50 70 0 0
0 0 0 0 0 40 90 90 40 70 0
0 0 0 0 0 0 50 70 85 50 0
0 0 0 0 0 0 66 60 0 80 80
0 0 0 0 0 0 50 50 0 90 88
```

#### 실행결과 1

```py
970
```

<br>

### ⌨️ 문제 풀이

1.  선수 11명을 포지션 11개에 **하나씩 짝지어** 능력치 합을 최대로 만드는 문제다.  
    순열을 전부 보면 11! = 약 4천만이라 그냥은 무겁다.

2.  그런데 **선수마다 적합한 포지션이 최대 5개**라는 조건이 있다.  
    그래서 실제 가지 수는 5¹¹ 보다 훨씬 작고, 중복 배치까지 걸러지면 금방 끝난다.

3.  `solve(cnt)` 는 **`cnt` 번 선수의 포지션을 정한다.** 선수를 하나씩 채워 나가는 방식이다.

4.  고를 수 있는 포지션은 **능력치가 0이 아니고 아직 비어 있는 자리**뿐이다.

    ```py
    if board[cnt][i] != 0 and position[i] == 0:
    ```

5.  고르면 `position[i]` 에 그 능력치를 넣고 다음 선수로 내려간다. 돌아오면 다시 0으로 비운다.

    ```py
    position[i] = board[cnt][i]
    board[cnt][i] = 0
    solve(cnt + 1)
    board[cnt][i] = position[i]
    position[i] = 0
    ```

6.  `position[i]` 가 0이 아닌 것이 곧 "그 자리에 누가 있다"는 표시라 별도의 방문 배열이 필요 없다.

7.  11명을 다 배치하면 `position` 의 합이 그 배치의 점수다. `ans` 를 갱신한다.

    ```py
    if cnt == 11:
        if 0 not in position:
            ans = max(ans, sum(position))
    ```

8.  11명이 서로 다른 자리에 들어갔으면 자리도 11개가 전부 차므로 `0 not in position` 은 항상 참이다.  
    안전장치로 남겨 둔 셈이다.

9.  테스트 케이스마다 `board`, `position`, `ans` 를 새로 만든다.

<br>

### 🖥 소스 코드

```py
from sys import stdin


def solve(cnt):
    if cnt == 11:
        global ans
        if 0 not in position:
            ans = max(ans, sum(position))
        return

    for i in range(11):
        if board[cnt][i] != 0 and position[i] == 0:
            position[i] = board[cnt][i]
            board[cnt][i] = 0
            solve(cnt + 1)
            board[cnt][i] = position[i]
            position[i] = 0


for tc in range(int(stdin.readline())):
    board = []
    for _ in range(11):
        board.append(list(map(int, stdin.readline().split())))

    ans = 0
    position = [0 for __ in range(11)]

    solve(0)
    print(ans)
```

<br>

### 💾 느낀점

1.  **"적합한 포지션이 최대 5개"** 라는 조건이 이 문제를 완전탐색으로 풀 수 있게 만들어 줬다.  
    조건을 못 봤으면 이분 매칭이나 DP를 찾아 헤맸을 것이다.

2.  능력치 0을 "불가능"으로 쓰고, `position` 의 0을 "빈 자리"로 쓰는 게 겹쳐서 잠깐 헷갈렸다.  
    둘 다 0이지만 의미가 다르다.

3.  `board[cnt][i] = 0` 으로 잠깐 지웠다가 되돌리는 부분은 사실 없어도 된다.  
    같은 선수를 두 번 보지 않기 때문이다.

4.  최댓값을 전역 변수로 들고 다니는 구조라 테스트 케이스마다 초기화를 빼먹기 쉽다.  
    여러 케이스가 들어오는 문제에서 제일 자주 하는 실수인 것 같다.
