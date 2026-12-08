---
author: ["Jxun-h"]
title: "[BOJ] 17406 배열 돌리기 4 with Python"
date: "2026-12-08 09:08:00+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "백트래킹", "브루트포스", "구현", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/17406" target="_blank">BOJ 17406 배열 돌리기 4</a>

<br>

### 💡 조건

1.  크기가 N × M 인 배열 A의 **값**은 **각 행에 있는 모든 수의 합 중 최솟값**을 의미한다.

2.  **회전 연산**은 세 정수 (r, c, s)로 이루어져 있고, 가장 왼쪽 윗 칸이 (r-s, c-s), 가장 오른쪽 아랫 칸이 (r+s, c+s)인 **정사각형을 시계 방향으로 한 칸씩** 돌린다.

3.  **회전 연산은 모두 한 번씩 사용**해야 하며 **사용하는 순서는 임의로** 정해도 된다.

4.  첫째 줄에 N, M, K가 주어진다. (3 ≤ N, M ≤ 50, 1 ≤ K ≤ 6)

5.  회전 연산을 모두 사용했을 때 **배열 A의 값의 최솟값**을 출력한다.

6.  **백트래킹, 브루트포스, 구현 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
5 6 2
1 2 3 2 5 6
3 8 7 2 1 3
8 2 3 1 4 5
3 4 5 1 1 1
9 3 2 1 4 3
3 4 2
4 2 1
```

#### 실행결과 1

```py
12
```

<br>

### ⌨️ 문제 풀이

1.  K가 **6 이하**라 연산 순서의 경우의 수가 많아야 6! = 720 가지다.  
    모든 순서를 다 해 보고 가장 작은 값을 고르면 된다.

2.  `permutations(RCS, K)` 로 순서를 전부 만든다. 순서마다 **원본 배열을 복사**해서 돌린다.

    ```py
    for perm in permutations(RCS, K):
        temp = deepcopy(A)
    ```

3.  복사를 빼먹으면 앞 순서의 결과가 다음 순서에 섞인다.

4.  회전 하나는 **정사각형을 껍질 단위로 나눠** 처리한다. `i` 가 커질수록 안쪽 껍질이다.

    ```py
    top = [r-s+i-1, c-s+i-1]
    bottom = [r+s-i-1, c+s-i-1]
    ```

5.  입력 좌표가 1부터라 -1 을 해서 배열 인덱스로 맞춘다.

6.  껍질을 도는 방법은 **왼쪽 위에서 시작해 네 방향으로 차례로 끝까지 밀고 가는** 것이다.

    ```py
    for i in range(4):
        while True:
            nx = nx + dx[i]
            ny = ny + dy[i]
            ...
            tmp, temp[nx][ny] = temp[nx][ny], tmp
    ```

7.  `tmp` 에 이전 칸의 값을 들고 다니면서 한 칸씩 밀어 넣는 방식이라 별도의 버퍼가 필요 없다.

8.  범위를 벗어나면 한 칸 되돌리고 다음 방향으로 꺾는다.

9.  회전이 끝나면 각 행의 합 중 최솟값을 구해 `res` 와 비교한다.

<br>

### 🖥 소스 코드

```py
from itertools import permutations
from copy import deepcopy

N, M, K = map(int, input().split())
A = [list(map(int, input().split())) for _ in range(N)]
RCS = [list(map(int, input().split())) for _ in range(K)]
dx = [0, 1, 0, -1]
dy = [1, 0, -1, 0]
res = 1e9

for perm in permutations(RCS,K):
  temp = deepcopy(A)
  for r, c, s in perm:
    for i in range(0, s):
      top = [r-s+i-1, c-s+i-1]
      bottom = [r+s-i-1, c+s-i-1]
      nx, ny = top
      tmp = temp[nx][ny]

      for i in range(4):
        while True:
          nx = nx + dx[i]
          ny = ny + dy[i]
          if not (nx >= top[0] and nx <= bottom[0] and ny >= top[1] and ny <= bottom[1]):
            nx = nx - dx[i]
            ny = ny - dy[i]
            break
          tmp, temp[nx][ny] = temp[nx][ny], tmp

  for row in temp:
    res = min(res, sum(row))
print(res)
```

<br>

### 💾 느낀점

1.  **구현량이 많은 문제**였다. 회전 자체를 정확히 짜는 데 시간이 제일 많이 들었다.

2.  껍질을 하나씩 벗겨 가며 도는 구조가 핵심이었다.  
    한 껍질을 도는 동안 값을 하나 들고 다니며 밀어 넣는 방식이 깔끔했다.

3.  순서를 전부 해 봐야 한다는 조건 덕분에 `permutations` 를 쓰면 바깥은 간단했다.  
    대신 매번 `deepcopy` 가 들어가 비용이 붙는다.

4.  1-인덱스와 0-인덱스가 섞여서 `-1` 이 여기저기 붙었다.  
    입력을 받을 때 한 번에 변환해 뒀으면 더 읽기 좋았을 것 같다.
