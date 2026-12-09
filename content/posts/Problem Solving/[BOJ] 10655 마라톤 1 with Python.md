---
author: ["Jxun-h"]
title: "[BOJ] 10655 마라톤 1 with Python"
date: "2026-12-09 11:02:30+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "구현", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/10655" target="_blank">BOJ 10655 마라톤 1</a>

<br>

### 💡 조건

1.  체크포인트 N개를 **순서대로** 지나며 달린다.

2.  중간 체크포인트 **하나를 건너뛸 수 있다.** 1번과 N번은 건너뛸 수 없다.

3.  거리는 **맨해튼 거리**(좌표 차이의 절댓값 합)로 잰다.

4.  달려야 하는 **최소 거리**를 출력한다.

5.  3 ≤ N ≤ 100,000 이다.

6.  **구현 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
4
0 0
8 3
11 -1
10 0
```

#### 실행결과 1

```py
14
```

<br>

### ⌨️ 문제 풀이

1.  하나를 건너뛸 때 줄어드는 거리는 **그 지점 주변에서만** 결정된다.
    i번을 건너뛰면 `i-1 → i → i+1` 이 `i-1 → i+1` 로 바뀐다.

2.  그래서 각 i마다 **줄어드는 양**을 구하고 그중 가장 큰 값을 찾는다.

    ```py
    diff = (앞뒤로 나눠 가는 거리) - (바로 가는 거리)
    ```

3.  삼각부등식에 의해 이 값은 음수가 되지 않으므로, 가장 큰 값을 고르면 된다.

4.  전체 거리는 1번부터 N번까지 이어서 더해 구한다.

    ```py
    res += (abs(temp[i][0] - xtemp) + abs(temp[i][1] - ytemp))
    ```

5.  마지막에 **전체 거리에서 가장 큰 절약분을 빼면** 답이다.

6.  체크포인트가 10만 개라 각 후보마다 전체를 다시 계산하면 늦는다.
    주변 세 점만 보는 덕분에 한 번씩만 훑고 끝난다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

n = int(stdin.readline())
temp = [0 for _ in range(n)]

for i in range(n):
    temp[i] = list(map(int, stdin.readline().split()))

Max_diff = 0
for i in range(1, n - 1):
    diff = (
                   abs(temp[i+1][0]-temp[i][0]) + abs(temp[i+1][1]-temp[i][1])
                   + abs(temp[i][0]-temp[i-1][0]) + abs(temp[i][1]-temp[i-1][1])
           ) - (
            abs(temp[i+1][0]-temp[i-1][0]) + abs(temp[i+1][1]-temp[i-1][1])
    )

    Max_diff = max(diff, Max_diff)

xtemp = temp[0][0]
ytemp = temp[0][1]
res = 0

for i in range(1, n):
    res += (abs(temp[i][0] - xtemp) + abs(temp[i][1] - ytemp))
    xtemp = temp[i][0]
    ytemp = temp[i][1]

print(res - Max_diff)
```

<br>

### 💾 느낀점

"하나를 빼면 얼마나 줄어드는가"를 지점마다 따로 구할 수 있다는 걸 알아채면 두 번의 반복으로 끝나는 문제였다.
전체를 다시 계산하고 싶어지는 충동을 참는 것이, 입력 크기가 큰 문제에서 늘 중요한 것 같다.
