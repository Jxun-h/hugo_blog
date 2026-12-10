---
author: ["Jxun-h"]
title: "[BOJ] 15784 질투진서 with Python"
date: "2026-12-10 09:30:20+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "구현", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/15784" target="_blank">BOJ 15784 질투진서</a>

<br>

### 💡 조건

1.  N행 N열의 자리에 사람들이 앉아 있고 각자 **매력지수 X[i][j]** 를 가진다. (1 ≤ N ≤ 1000, 1 ≤ X ≤ 50000)

2.  진서가 앉은 자리의 행 a와 열 b가 주어진다.

3.  진서는 **같은 행 또는 같은 열**에 앉은 사람만 볼 수 있다.

4.  자신보다 매력지수가 높은 사람이 있으면 `ANGRY`, 없으면 `HAPPY` 를 출력한다.

5.  **구현 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
5 3 2
10 2 3 24 4
21 4 5 12 1
24 52 4 2 2
2 4 3 2 32
1 4 32 2 4
```

#### 실행결과 1

```py
HAPPY
```

<br>

### ⌨️ 문제 풀이

1.  볼 수 있는 범위가 **한 행과 한 열**뿐이므로 전체를 볼 필요가 없다.

2.  진서의 매력지수를 먼저 꺼내 두고, 같은 열을 위에서 아래로, 같은 행을 왼쪽에서 오른쪽으로 훑는다.

    ```py
    k = arr[x][y]
    if arr[x_1][y] > k:
        print('ANGRY')
    ```

3.  두 방향을 **한 반복 안에서 번갈아** 확인하도록 했다. 어느 쪽에서든 먼저 찾으면 바로 끝낸다.

4.  두 방향 모두 끝까지 갔는데 아무도 없으면 `HAPPY` 를 출력한다.

5.  입력의 행·열 번호는 1부터이므로 1을 빼서 인덱스로 쓴다.

6.  자기 자신도 비교 대상에 들어가지만, 자기보다 큰 값일 수는 없으므로 결과에 영향을 주지 않는다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

arr = []
n, x, y = map(int, stdin.readline().split())

for step in range(n):
    arr.append(list(map(int, stdin.readline().split())))

x -= 1
y -= 1
k = arr[x][y]
x_1, y_1 = 0, 0

while 1:
    if x_1 != n:
        if arr[x_1][y] > k:
            print('ANGRY')
            break
        else:
            x_1 += 1

    if y_1 != n:
        if arr[x][y_1] > k:
            print('ANGRY')
            break
        else:
            y_1 += 1

    if x_1 == y_1 == n:
        print('HAPPY')
        break
```

<br>

### 💾 느낀점

볼 수 있는 범위를 좁게 제한해 둔 덕분에 N이 1000이어도 확인할 칸은 2N개뿐이었다.
한 반복 안에서 두 방향을 같이 훑도록 적었는데, 따로 두 번 도는 쪽이 읽기에는 더 나았을 것 같다.
