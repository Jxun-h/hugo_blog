---
author: ["Jxun-h"]
title: "[BOJ] 15686 치킨 배달 with Python"
date: "2026-12-08 09:02:00+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "백트래킹", "브루트포스", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/15686" target="_blank">BOJ 15686 치킨 배달</a>

<br>

### 💡 조건

1.  크기가 N × N인 도시가 있다. 각 칸은 **빈 칸(0), 집(1), 치킨집(2)** 중 하나다.

2.  **치킨 거리**는 집과 가장 가까운 치킨집 사이의 거리다. 도시의 치킨 거리는 **모든 집의 치킨 거리의 합**이다.

3.  두 칸 사이의 거리는 **|r₁-r₂| + |c₁-c₂|** 로 구한다.

4.  도시의 치킨집 중에서 **최대 M개를 고르고 나머지는 폐업**시키려고 한다.

5.  폐업시키지 않을 치킨집을 **최대 M개** 골랐을 때 **도시의 치킨 거리의 최솟값**을 구한다.

6.  **백트래킹, 브루트포스 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
5 3
0 0 1 0 0
0 0 2 0 1
0 1 2 0 0
0 0 1 0 0
0 0 0 0 2
```

#### 실행결과 1

```py
5
```

#### 예제 2

```py
5 2
0 2 0 1 0
1 0 1 0 0
0 0 0 0 0
2 0 0 1 1
2 2 0 1 2
```

#### 실행결과 2

```py
10
```

#### 예제 3

```py
5 1
1 2 0 0 0
1 2 0 0 0
1 2 0 0 0
1 2 0 0 0
1 2 0 0 0
```

#### 실행결과 3

```py
11
```

#### 예제 4

```py
5 1
1 2 0 2 1
1 2 0 2 1
1 2 0 2 1
1 2 0 2 1
1 2 0 2 1
```

#### 실행결과 4

```py
32
```

<br>

### ⌨️ 문제 풀이

1.  치킨집이 **최대 13개**라는 조건이 있어서 M개를 고르는 조합이 많아야 C(13, 6) = 1,716 가지다.  
    전부 골라 보고 거리 합을 재면 된다.

2.  입력을 받으면서 **집과 치킨집의 좌표를 따로 모아** 둔다. 빈 칸은 쓸 일이 없다.

    ```py
    if data[y] == 1:
        houses.append([x + 1, y + 1])
    elif data[y] == 2:
        bbqs.append([x + 1, y + 1])
    ```

3.  `combinations(bbqs, m)` 으로 **남길 치킨집 M개의 조합**을 전부 만든다.

4.  조합 하나마다 **집마다 가장 가까운 치킨집까지의 거리**를 구해 더한다.

    ```py
    for house in houses:
        tmp2 = 1e9
        for bbq in bbqs:
            tmp2 = min(tmp2, abs(house[0]-bbq[0]) + abs(house[1]-bbq[1]))
        tmp1 += tmp2
    ```

5.  거리는 유클리드가 아니라 **맨해튼 거리**다. 행 차이와 열 차이를 절댓값으로 더한다.

6.  합이 지금까지의 `result` 보다 작으면 갱신한다.

7.  "최대 M개"라고 되어 있지만 **치킨집을 적게 남길수록 거리가 커지므로** 정확히 M개를 고르면 된다.

8.  집은 최대 2N개, 즉 100개까지라 조합마다 100 × M 번 계산이다. 전체로 보면 가볍다.

9.  `combinations` 가 조합을 알아서 만들어 주므로 직접 백트래킹을 짤 필요가 없었다.

<br>

### 🖥 소스 코드

```py
from sys import stdin
from itertools import combinations

n, m = map(int, stdin.readline().rstrip().split())
houses, bbqs = [], []

for x in range(n):
    data = list(map(int, stdin.readline().split()))
    for y in range(len(data)):
        if data[y] == 1:
            houses.append([x + 1, y + 1])
        elif data[y] == 2:
            bbqs.append([x + 1, y + 1])

comb_bbq = list(combinations(bbqs, m))

result = 1e9

for bbqs in comb_bbq:
    tmp1 = 0
    for house in houses:
        tmp2 = 1e9
        for bbq in bbqs:
            tmp2 = min(tmp2, abs(house[0]-bbq[0]) + abs(house[1]-bbq[1]))

        tmp1 += tmp2

    result = min(tmp1, result)

print(result)
```

<br>

### 💾 느낀점

1.  **치킨집이 최대 13개**라는 숨은 조건이 이 문제의 핵심이었다.  
    N이 50이라 겁먹기 쉽지만 실제로 골라야 할 건 13개 중 M개뿐이다.

2.  "최대 M개"를 "정확히 M개"로 바꿔 읽어도 되는 이유를 짚고 넘어갔다.  
    치킨집을 하나 더 남겨서 손해 볼 일은 없기 때문이다.

3.  거리 계산을 집마다 다시 하는 게 중복처럼 보였는데, 조합이 바뀌면 가장 가까운 치킨집도 바뀌니 어쩔 수 없었다.

4.  반복문 변수 이름으로 `bbqs` 를 다시 써 버려서 원본 목록을 덮어쓰고 있다.  
    돌아가긴 하지만 나중에 읽을 때 헷갈릴 코드다.
