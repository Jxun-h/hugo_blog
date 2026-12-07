---
author: ["Jxun-h"]
title: "[BOJ] 2667 단지번호붙이기 with Python"
date: "2026-12-07 17:25:00+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "DFS", "BFS", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/2667" target="_blank">BOJ 2667 단지번호붙이기</a>

<br>

### 💡 조건

1.  정사각형 모양의 지도가 있다. **1은 집이 있는 곳**, **0은 집이 없는 곳**을 나타낸다.

2.  연결된 집들의 모임인 **단지**를 정의하고, 단지에 번호를 붙이려 한다.

3.  여기서 **연결되었다는 것은 어떤 집이 좌우, 혹은 아래위로 다른 집이 있는 경우**를 말한다.  
    **대각선상에 집이 있는 경우는 연결된 것이 아니다.**

4.  첫 번째 줄에는 지도의 크기 N(정사각형이므로 가로와 세로의 크기는 같으며 5 ≤ N ≤ 25)이 입력된다.

5.  그다음 N줄에는 각각 N개의 자료(0 혹은 1)가 입력된다.

6.  첫 번째 줄에는 **총 단지 수**를 출력하고, 각 단지 내 집의 수를 **오름차순으로 정렬하여 한 줄에 하나씩** 출력한다.

7.  **DFS, BFS 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
7
0110100
0110101
1110101
0000111
0100000
0111110
0111000
```

#### 실행결과 1

```py
3
7
8
9
```

<br>

### ⌨️ 문제 풀이

1.  연결 요소를 세면서 **각 덩어리의 크기까지 같이** 구하는 문제다.

2.  입력이 공백 없이 붙어서 들어오므로 한 글자씩 쪼개 정수로 바꾼다.

    ```py
    arr.append(list(map(int, list(stdin.readline().rstrip()))))
    ```

3.  범위 검사는 `boolean(x, y)` 로 따로 뺐다. 정사각형이라 가로세로 모두 `len(arr)` 로 본다.

4.  `dfs` 는 **`(방문했는지, 지금까지 센 집 수)` 두 개를 같이 돌려준다.**  
    전역 변수를 쓰지 않고 개수를 올려 보내기 위한 방식이다.

    ```py
    def dfs(x, y, arr, cnt):
        ...
        return True, cnt
    ```

5.  집이 있는 칸에 도착하면 0으로 지우고 `cnt` 를 1 늘린 뒤 네 방향으로 내려간다.  
    **내려간 결과의 `cnt` 를 다시 받아야** 숫자가 누적된다.

    ```py
    for i in range(4):
        chk, cnt = dfs(x + dx[i], y + dy[i], arr, cnt)
    ```

6.  대각선은 연결로 치지 않으므로 `dx`, `dy` 는 네 방향만 둔다.

7.  바깥 이중 반복에서 1인 칸을 만나면 `cnt` 를 0으로 초기화하고 `dfs` 를 부른다.  
    돌려받은 개수를 `res` 에 넣는다.

8.  마지막에 `len(res)` 로 단지 수를 찍고, `res` 를 정렬해 한 줄에 하나씩 출력한다.

9.  N이 25라 칸이 625개뿐이지만 한 덩어리가 통째로 이어질 수 있어 `setrecursionlimit(10 ** 6)` 을 걸어 두었다.

<br>

### 🖥 소스 코드

```py
from sys import stdin, setrecursionlimit

setrecursionlimit(10 ** 6)

n = int(stdin.readline())
arr, res = [], []

for _ in range(n):
    arr.append(list(map(int, list(stdin.readline().rstrip()))))

dx, dy = [1, 0, 0, -1], [0, 1, -1, 0]


def boolean(x, y):
    if x < 0 or y < 0 or x >= len(arr) or y >= len(arr):
        return 0
    return 1


def dfs(x, y, arr, cnt):
    if not boolean(x, y):
        return False, cnt

    if arr[x][y] == 1:
        arr[x][y] = 0
        cnt += 1
        for i in range(4):
            chk, cnt = dfs(x + dx[i], y + dy[i], arr,cnt)
        return True, cnt

    return False, cnt


for x in range(n):
    for y in range(n):
        if arr[x][y] == 1:
            cnt = 0
            k, cnt = dfs(x, y, arr, cnt)
            if k:
                res.append(cnt)


print(len(res))
res.sort()
for i in range(len(res)):
    print(res[i])
```

<br>

### 💾 느낀점

1.  연결 요소 문제의 가장 기본 형태인데, **크기를 같이 들고 올라오는** 부분에서 한 번 막혔다.  
    재귀 결과를 받아서 다시 넘기는 구조가 처음엔 어색했다.

2.  전역 변수로 `cnt` 를 쓰면 훨씬 짧아지는데, 반환값으로 주고받는 쪽이 함수만 보고도 흐름이 보여서 마음에 들었다.

3.  `chk` 는 사실 쓰지 않는 값이다. 반환값 두 개 중 하나만 필요한 자리가 생기는 게 조금 아쉬웠다.

4.  "대각선은 연결이 아니다"라는 한 줄 때문에 방향 배열이 네 개로 정해진다.  
    비슷해 보이는 문제라도 이 조건은 꼭 확인해야겠다.
