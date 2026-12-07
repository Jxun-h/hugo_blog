---
author: ["Jxun-h"]
title: "[BOJ] 12886 돌 그룹 with Python"
date: "2026-12-07 18:12:00+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "BFS", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/12886" target="_blank">BOJ 12886 돌 그룹</a>

<br>

### 💡 조건

1.  돌은 세 개의 그룹으로 나누어져 있으며 각각의 그룹에는 돌이 **A, B, C개**가 있다.  
    강호는 모든 그룹에 있는 돌의 개수를 **같게** 만들려고 한다.

2.  각 단계는 다음과 같다. **크기가 같지 않은 두 그룹**을 고른 뒤, 돌의 개수가 작은 쪽을 X, 큰 쪽을 Y라고 한다.

3.  그 다음 X에 있는 돌의 개수를 **X+X** 개로, Y에 있는 돌의 개수를 **Y-X** 개로 만든다.

4.  첫째 줄에 A, B, C가 주어진다. (1 ≤ A, B, C ≤ 500)

5.  돌을 같은 개수로 만들 수 있으면 **1**, 아니면 **0** 을 출력한다.

6.  **BFS 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
10 15 35
```

#### 실행결과 1

```py
1
```

#### 예제 2

```py
1 1 2
```

#### 실행결과 2

```py
0
```

<br>

### ⌨️ 문제 풀이

1.  **돌의 총합은 절대 변하지 않는다.** X가 X+X 가 되고 Y가 Y-X 가 되니 늘어난 만큼 줄어든다.

2.  그래서 **합이 3으로 나누어떨어지지 않으면 애초에 불가능**하다. 여기서 바로 0을 돌려준다.

    ```py
    if sum_val % 3 != 0:
        return 0
    ```

3.  합이 일정하므로 **두 그룹의 개수만 알면 나머지 하나는 저절로 정해진다.**  
    그래서 상태를 `(a, b)` 두 개로만 잡고 `visited` 를 2차원으로 둔다.

4.  합이 최대 1,500이라 `visited` 를 1501 × 1501 로 잡아 두면 충분하다.

5.  큐에서 꺼낼 때마다 세 그룹의 현재 값을 `temp_res` 에 복원한다. 세 번째 값은 `sum_val - a - b` 다.

    ```py
    temp_res = [a, b, sum_val - a - b]
    ```

6.  세 그룹 중 두 개를 고르는 경우를 이중 반복으로 전부 돌린다.  
    `temp_res[i] < temp_res[j]` 일 때만 옮기므로 작은 쪽과 큰 쪽이 자동으로 정해진다.

7.  옮긴 뒤의 두 값 `num1`, `num2` 를 아직 안 가 본 상태면 큐에 넣는다.

8.  탐색이 끝난 뒤 `visited[sum_val // 3][sum_val // 3]` 이 켜져 있는지 보면 된다.  
    두 그룹이 평균이면 나머지 하나도 평균이기 때문이다.

9.  상태가 많아야 1,500 × 1,500 이라 전부 훑어도 돌아간다.

<br>

### 🖥 소스 코드

```py
from collections import deque
from sys import stdin

a, b, c = map(int, stdin.readline().split())
visited = [[0] * 1501 for _ in range(1501)]


def solve(a, b, c):
    sum_val = a + b + c

    if sum_val % 3 != 0:
        return 0

    q = deque()
    q.append((a, b))
    visited[a][b] = 1

    while q:
        a, b = q.popleft()
        temp_res = [a, b, sum_val - a - b]

        for i in range(3):
            for j in range(3):
                if temp_res[i] < temp_res[j]:
                    num1 = temp_res[i] * 2
                    num2 = temp_res[j] - temp_res[i]

                    if not visited[num1][num2]:
                        visited[num1][num2] = 1
                        q.append((num1, num2))

    return visited[sum_val//3][sum_val//3]


print(solve(a, b, c))
```

<br>

### 💾 느낀점

1.  **합이 변하지 않는다**는 것 하나로 문제가 확 쉬워졌다.  
    3으로 안 나누어떨어지면 바로 끝낼 수 있고, 상태도 2차원으로 줄어든다.

2.  상태를 세 개가 아니라 두 개로 줄이는 발상이 핵심이었다.  
    3차원으로 잡았으면 메모리부터 감당이 안 됐을 것이다.

3.  큐에 넣는 `(num1, num2)` 가 "어느 그룹"인지 신경 쓰지 않아도 된다는 걸 늦게 알았다.  
    어차피 세 값을 다시 복원해서 모든 쌍을 보니까 순서는 상관없었다.

4.  도달 가능한지만 보면 되는 문제라 거리를 셀 필요가 없었다.  
    **BFS 를 "최단 거리"가 아니라 "도달 여부"로 쓰는** 경우도 익혀 뒀다.
