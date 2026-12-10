---
author: ["Jxun-h"]
title: "[BOJ] 16967 배열 복원하기 with Python"
date: "2026-12-10 09:52:00+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "구현", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/16967" target="_blank">BOJ 16967 배열 복원하기</a>

<br>

### 💡 조건

1.  배열 B는 크기 H×W인 배열 A와, A를 **아래로 X칸·오른쪽으로 Y칸** 옮긴 것을 겹쳐 만든 (H+X)×(W+Y) 배열이다.

2.  겹치는 자리의 값은 두 값을 **더한 것**이다.

3.  B와 X, Y가 주어질 때 원래 배열 **A를 복원**해 출력한다.

4.  **구현 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
2 4 1 1
1 2 3 4 0
5 7 9 11 4
0 5 6 7 8
```

#### 실행결과 1

```py
1 2 3 4
5 6 7 8
```

#### 예제 2

```py
3 3 2 1
1 2 3 0
4 5 6 0
7 9 11 3
0 4 5 6
0 7 8 9
```

#### 실행결과 2

```py
1 2 3
4 5 6
7 8 9
```

<br>

### ⌨️ 문제 풀이

1.  **겹치지 않는 윗부분부터** 채워 나가면 아래쪽은 뺄셈으로 구할 수 있다.

2.  위에서 X줄은 옮겨진 배열이 아직 닿지 않으므로 B의 값이 곧 A의 값이다.

    ```py
    for i in range(h - (h - x)):
        A.append(B[i][:w])
    ```

3.  그 아래부터는 `B[i][j] = A[i][j] + A[i-X][j-Y]` 이므로, **이미 구한 위쪽 값을 빼면** A가 나온다.

    ```py
    temp.append(B[i][j] - A[i - x][(j - y)])
    ```

4.  왼쪽에서 Y칸 안쪽은 옮겨진 배열이 닿지 않으므로 그대로 가져온다.

5.  위에서 아래로 순서대로 채우기 때문에, 뺄 값이 필요할 때는 항상 이미 구해져 있다.

6.  구한 A를 줄 단위로 출력하면 끝난다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

h, w, x, y = map(int, stdin.readline().split())
A = []
B = []

for _ in range(h + x):
    B.append(list(map(int, stdin.readline().split())))

for i in range(h - (h - x)):
    A.append(B[i][:w])

for i in range(x, h):
    data = B[i]
    temp = []
    for j in range(w):
        if j - y < 0:
            temp.append(B[i][j])
        else:
            temp.append(B[i][j] - A[i - x][(j - y)])

    A.append(temp)

for i in A:
    print(*i)
```

<br>

### 💾 느낀점

겹쳐 만든 배열을 되돌리는 문제인데, 겹치지 않는 부분이 어디인지 찾으면 나머지는 순서대로 빼 나가면 됐다.
문제를 거꾸로 읽어 "무엇이 이미 정해져 있는가" 를 먼저 찾는 연습이 되는 문제였다.
