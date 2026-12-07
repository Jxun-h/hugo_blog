---
author: ["Jxun-h"]
title: "[BOJ] 2251 물통 with Python"
date: "2026-12-07 16:55:00+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "BFS", "그래프 이론", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/2251" target="_blank">BOJ 2251 물통</a>

<br>

### 💡 조건

1.  각각 부피가 A, B, C(1 ≤ A, B, C ≤ 200)리터인 **세 개의 물통**이 있다.

2.  처음에는 **A와 B가 비어 있고 C는 가득** 차 있다.

3.  물은 한 물통에서 다른 물통으로만 부을 수 있는데, **한 물통이 비거나, 다른 한 물통이 가득 찰 때까지** 부을 수 있다.

4.  이 과정에서 **손실되는 물은 없다**고 가정한다.

5.  이와 같은 과정을 거치다보면 **세 번째 물통(C)에 담겨있는 물의 양**이 변할 수도 있다.

6.  **첫 번째 물통(A)이 비어 있을 때**, 세 번째 물통(C)에 담겨있을 수 있는 물의 양을 **모두 구하는** 프로그램을 작성하시오.

7.  첫째 줄에 공백으로 구분하여 답을 출력하며 각 용량은 **오름차순으로 정렬**한다.

8.  **BFS, 그래프 이론 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
8 9 10
```

#### 실행결과 1

```py
1 2 8 9 10
```

<br>

### ⌨️ 문제 풀이

1.  물통의 상태 `(x, y, z)` 를 하나의 **정점**으로 보고, 물을 붓는 행동을 **간선**으로 보면 그래프 탐색 문제가 된다.

2.  물의 총량이 항상 C로 일정하므로 **`x` 와 `y` 만 알면 `z` 는 자동으로 정해진다.**  
    그래서 방문 배열 `check` 를 2차원으로만 잡았다.

    ```py
    check = [[0] * 201 for i in range(201)]
    ```

3.  시작 상태는 `[0, 0, c]` 다. A와 B가 비어 있고 C가 가득 찬 상태다.

4.  큐에서 꺼낼 때 이미 본 상태면 건너뛴다.  
    넣을 때 거르지 않고 **꺼낼 때 한 번에 거르는** 방식이라 코드가 단순해진다.

    ```py
    if check[x][y] == 1:
        continue
    check[x][y] = 1
    ```

5.  A가 비어 있는 상태(`x == 0`)를 만나면 그때의 `z` 를 `ans` 에 표시해 둔다.

6.  붓는 경우는 **순서쌍 6가지**다. A→B, A→C, B→A, B→C, C→A, C→B 를 전부 적는다.

7.  각 경우마다 **받는 쪽이 넘치는지**를 먼저 본다.  
    넘치면 받는 쪽을 가득 채우고 남은 양을 주는 쪽에 남기고, 안 넘치면 주는 쪽을 전부 비운다.

    ```py
    if x + y > b:
        q.append([x + y - b, b, z])
    else:
        q.append([0, x + y, z])
    ```

8.  상태 수가 201 × 201 밖에 안 되고 간선이 6개씩이라 전부 훑어도 금방 끝난다.

9.  마지막에 `ans` 를 앞에서부터 돌면서 표시된 값만 출력하면 자동으로 오름차순이 된다.

<br>

### 🖥 소스 코드

```py
from collections import deque
from sys import stdin


def bfs():
    while q:
        x, y, z = q.popleft()

        if check[x][y] == 1:
            continue

        check[x][y] = 1

        if x == 0:
            ans[z] = 1

        if x + y > b:
            q.append([x + y - b, b, z])
        else:
            q.append([0, x + y, z])

        if x + z > c:
            q.append([x + z - c, y, c])
        else:
            q.append([0, y, x + z])

        if y + x > a:
            q.append([a, y + x - a, z])
        else:
            q.append([y + x, 0, z])

        if y + z > c:
            q.append([x, y + z - c, c])
        else:
            q.append([x, 0, y + z])

        if z + x > a:
            q.append([a, y, z + x - a])
        else:
            q.append([z + x, y, 0])

        if z + y > b:
            q.append([x, b, z + y - b])
        else:
            q.append([x, z + y, 0])


a, b, c = map(int, stdin.readline().split())
check = [[0] * 201 for i in range(201)]
ans = [0 for _ in range(201)]
q = deque()
q.append([0, 0, c])
bfs()
for i in range(201):
    if ans[i]:
        print(i, end=" ")
```

<br>

### 💾 느낀점

1.  상태를 정점으로 바꾸면 그래프 문제가 된다는 걸 가장 잘 보여 주는 문제였다.  
    물통 세 개라는 설정만 걷어내면 그냥 BFS 다.

2.  **총량이 일정하니 두 개만 기록하면 된다**는 걸 알아챈 게 제일 큰 수확이었다.  
    3차원으로 잡아도 되지만 2차원이 훨씬 가볍다.

3.  붓는 경우 여섯 가지를 손으로 다 적는 게 지루해서 반복문으로 돌릴까 하다가,  
    **각 경우를 눈으로 확인하는 쪽이 실수가 적을 것 같아** 그냥 펼쳐 썼다.

4.  정렬을 따로 하지 않고 표시 배열을 앞에서부터 읽는 것만으로 오름차순이 된다는 게 깔끔했다.  
    값의 범위가 작을 때 쓸 만한 방법인 것 같다.
