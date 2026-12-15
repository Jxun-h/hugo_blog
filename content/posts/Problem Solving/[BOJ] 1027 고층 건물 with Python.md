---
author: ["Jxun-h"]
title: "[BOJ] 1027 고층 건물 with Python"
date: "2026-12-15 19:00:30+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "수학", "기하학", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/1027" target="_blank">BOJ 1027 고층 건물</a>

<br>

### 💡 조건

1.  i번째 빌딩은 (i, 0)부터 (i, 높이)까지의 선분이다.

2.  두 빌딩의 **지붕을 잇는 선분이 다른 빌딩을 지나거나 접하지 않으면** 서로 보인다.

3.  가장 많은 빌딩이 보이는 빌딩에서 **보이는 빌딩의 수**를 출력한다.

4.  N은 50 이하, 높이는 10억 이하다.

5.  **수학, 기하 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
15
1 5 3 2 6 3 2 6 4 2 5 7 3 1 5
```

#### 실행결과 1

```py
7
```

#### 예제 2

```py
1
10
```

#### 실행결과 2

```py
0
```

#### 예제 3

```py
4
5 5 5 5
```

#### 실행결과 3

```py
2
```

#### 예제 4

```py
5
1 2 7 3 2
```

#### 실행결과 4

```py
4
```

<br>

### ⌨️ 문제 풀이

1.  한 빌딩에서 **오른쪽을 볼 때**, 가까운 것부터 차례로 보면서
    **지금까지의 기울기보다 더 가파르게 올라가는** 빌딩만 보인다.

    ```py
    if current is None or current < slope:
        current = slope
        visible_r += 1
    ```

2.  앞의 빌딩에 가려지면 기울기가 그보다 작아지므로 자연히 걸러진다.

3.  **왼쪽을 볼 때**는 부호가 반대라 기울기가 더 작아지는 경우만 세면 된다.

4.  기울기는 두 지붕을 잇는 직선의 기울기다.

    ```py
    def get_slope(a, b, c, d):
        return (d - b) / (c - a)
    ```

5.  빌딩마다 양쪽을 한 번씩 훑으므로 N이 50인 이 문제에서는 넉넉하다.

6.  "접하는 것도 안 된다"는 조건 때문에 **같은 기울기는 보이지 않는 것**으로 처리해야 한다.
    비교에 등호를 넣으면 틀린다.

<br>

### 🖥 소스 코드

```py
from sys import stdin


def get_slope(a, b, c, d):
    return (d - b) / (c - a)


answer = 0
n = int(stdin.readline())
buliding = list(map(int, stdin.readline().split()))

for i, y1 in enumerate(buliding):
    x1 = i + 1
    current, visible_r = None, 0

    for j in range(i + 1, n):
        if j == n:
            break
        x2 = j + 1
        y2 = buliding[j]
        slope = get_slope(x1, y1, x2, y2)

        if current is None or current < slope:
            current = slope
            visible_r += 1

    current, visible_l = None, 0
    for j in range(i - 1, -1, -1):
        if j == -1:
            break
        x2 = j + 1
        y2 = buliding[j]
        slope = get_slope(x1, y1, x2, y2)

        if current is None or current > slope:
            current = slope
            visible_l += 1

    answer = max(answer, visible_l + visible_r)

print(answer)
```

<br>

### 💾 느낀점

가려짐을 일일이 확인하려 하면 복잡한데, 기울기를 갱신해 가며 보는 방식으로 바꾸니 한 번 훑는 것으로 끝났다.
접하는 경우를 보이지 않는 것으로 봐야 한다는 조건이 비교 연산자 하나로 갈려서, 문장을 다시 읽어 확인했다.
