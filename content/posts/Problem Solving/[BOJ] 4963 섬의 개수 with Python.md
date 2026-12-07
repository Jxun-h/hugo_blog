---
author: ["Jxun-h"]
title: "[BOJ] 4963 섬의 개수 with Python"
date: "2026-12-07 17:35:00+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "DFS", "BFS", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/4963" target="_blank">BOJ 4963 섬의 개수</a>

<br>

### 💡 조건

1.  정사각형으로 이루어져 있는 섬과 바다 지도가 주어진다. **섬의 개수**를 센다.

2.  한 정사각형과 **가로, 세로 또는 대각선으로 연결되어 있는** 사각형은 걸어갈 수 있는 사각형이다.

3.  두 정사각형이 같은 섬에 있으려면 한 정사각형에서 다른 정사각형으로 걸어서 갈 수 있는 경로가 있어야 한다.

4.  입력은 여러 개의 테스트 케이스로 이루어져 있다.  
    각 테스트 케이스의 첫째 줄에는 지도의 너비 w와 높이 h가 주어진다. w와 h는 **50보다 작거나 같은** 양의 정수이다.

5.  둘째 줄부터 h개 줄에는 지도가 주어진다. **1은 땅, 0은 바다**이다.

6.  입력의 마지막 줄에는 **0이 두 개** 주어진다.

7.  **DFS, BFS 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
1 1
0
2 2
0 1
1 0
3 2
1 1 1
1 1 1
5 4
1 0 1 0 0
1 0 0 0 0
1 0 1 0 1
1 0 0 1 0
5 4
1 1 1 0 1
1 0 1 0 1
1 0 1 0 1
1 0 1 1 1
5 5
1 0 1 0 1
0 0 0 0 0
1 0 1 0 1
0 0 0 0 0
1 0 1 0 1
0 0
```

#### 실행결과 1

```py
0
1
1
3
1
9
```

<br>

### ⌨️ 문제 풀이

1.  연결 요소 세기인데 **대각선까지 연결로 치는** 점만 다르다. 방향이 네 개가 아니라 **여덟 개**다.

2.  `dfs` 안에서 상하좌우 네 번과 대각선 네 번, 총 여덟 번을 부른다.

    ```py
    dfs(x - 1, y)
    dfs(x, y - 1)
    dfs(x + 1, y)
    dfs(x, y + 1)

    dfs(x + 1, y + 1)
    dfs(x + 1, y - 1)
    dfs(x - 1, y + 1)
    dfs(x - 1, y - 1)
    ```

3.  범위를 벗어나면 함수 맨 앞에서 바로 `False` 를 돌려주므로 호출하는 쪽에서 검사할 필요가 없다.

4.  땅에 도착하면 **먼저 0으로 지우고** 여덟 방향으로 내려간다. 지우는 게 곧 방문 표시다.

5.  바깥 이중 반복에서 `dfs(x, y)` 가 참일 때만 `result` 를 1 늘린다.

6.  입력이 **w가 너비, h가 높이**라서 배열은 h행 w열이 된다.  
    `for step in range(h)` 로 줄을 받고, 탐색은 `for x in range(h)`, `for y in range(w)` 순이다.

7.  테스트 케이스가 몇 개인지 미리 알려 주지 않으므로 `while 1` 로 돌리다가 `w == h == 0` 이면 멈춘다.

    ```py
    if w == h == 0:
        break
    ```

8.  케이스마다 `arr` 과 `result` 를 새로 만들어야 앞 케이스의 땅이 남지 않는다.

9.  지도가 50 × 50 이면 한 덩어리가 2,500칸까지 갈 수 있어서 `setrecursionlimit(10 ** 6)` 으로 올려 두었다.

<br>

### 🖥 소스 코드

```py
import sys
sys.setrecursionlimit(10 ** 6)


def dfs(x, y):
    if x < 0 or y < 0 or x >= h or y >= w:
        return False

    if arr[x][y] == 1:
        arr[x][y] = 0

        dfs(x - 1, y)
        dfs(x, y - 1)
        dfs(x + 1, y)
        dfs(x, y + 1)

        dfs(x + 1, y + 1)
        dfs(x + 1, y - 1)
        dfs(x - 1, y + 1)
        dfs(x - 1, y - 1)

        return True

    return False


while 1:
    w, h = map(int, sys.stdin.readline().split())
    if w == h == 0:
        break

    arr = []
    result = 0

    for step in range(h):
        arr.append(list(map(int, sys.stdin.readline().rstrip().split())))

    for x in range(h):
        for y in range(w):
            if dfs(x, y):
                result += 1
    print(result)
```

<br>

### 💾 느낀점

1.  **대각선 한 줄이 추가됐을 뿐인데** 체감이 꽤 달랐다.  
    보통 쓰던 `dx`, `dy` 배열 대신 여덟 번을 직접 적었더니 빠뜨린 게 없는지 확인하기는 쉬웠다.

2.  w와 h의 순서가 가로, 세로라 배열 인덱스와 반대다.  
    이런 문제는 입력 변수 이름을 그대로 쓰면서 어느 쪽이 행인지 한 번 적어 두는 게 안전한 것 같다.

3.  테스트 케이스 개수를 안 주고 0 0 으로 끝내는 입력 형식은 처음에 당황스러웠다.  
    `while 1` 과 `break` 로 처리하면 된다는 걸 알고 나니 별것 아니었다.

4.  1 × 1 짜리 지도에 바다만 있는 경우처럼 **답이 0인 케이스**도 그냥 통과돼서 다행이었다.
