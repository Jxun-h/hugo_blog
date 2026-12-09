---
author: ["Jxun-h"]
title: "[BOJ] 10836 여왕벌 with Python"
date: "2026-12-09 11:12:30+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "구현", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/10836" target="_blank">BOJ 10836 여왕벌</a>

<br>

### 💡 조건

1.  M×M 벌집의 모든 칸이 **크기 1**로 시작한다.

2.  **제일 왼쪽 열과 제일 위쪽 행**의 애벌레는 하루에 0, 1, 2 중 정해진 만큼 자란다.
    자라는 정도는 **왼쪽 아래에서 위로 → 위쪽 행을 따라 오른쪽으로** 읽은 순서로 주어진다.

3.  나머지 칸은 **왼쪽·왼쪽 위·위쪽 중 가장 많이 자란 만큼** 자란다.

4.  N일이 지난 뒤 벌집의 모습을 출력한다.

5.  **구현 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
2 3
1 1 1
0 3 0
0 0 3
```

#### 실행결과 1

```py
5 6
4 6
```

#### 예제 2

```py
4 2
2 3 2
0 6 1
```

#### 실행결과 2

```py
3 3 4 5
3 3 4 5
2 3 4 5
2 3 4 5
```

<br>

### ⌨️ 문제 풀이

1.  실제로 M×M 전체를 갱신할 필요가 없다.
    **테두리(왼쪽 열 + 위쪽 행)만** 들고 있으면 나머지는 그 값으로 정해진다.

2.  테두리는 왼쪽 아래에서 위로 올라가 오른쪽으로 꺾이는 **ㄱ자 모양**이고, 칸 수는 `2M-1` 개다.

    ```py
    worm = [1]*(2*m-1)
    ```

3.  하루치 입력 `a b c` 는 **0만큼 자라는 칸 a개, 1만큼 b개, 2만큼 c개**를 뜻한다.
    읽은 순서가 그대로 테두리 순서이므로 구간별로 더하면 된다.

    ```py
    for idx in range(a,a+b):
        worm[idx] += 1
    for idx in range(a+b,2*m-1):
        worm[idx] += 2
    ```

4.  안쪽 칸은 세 이웃 중 최댓값을 따라가는데, 입력이 **감소하지 않는 형태**라 결국 그 열의 위쪽 행 값과 같아진다.

5.  그래서 각 행은 **그 행의 왼쪽 끝 값 하나 + 위쪽 행의 나머지 값들**로 만들어진다.

    ```py
    for idx in range(m-1,-1,-1):
        print(*([worm[idx]]+worm[m:]))
    ```

6.  테두리 배열에서 앞쪽 M개가 왼쪽 열(아래에서 위로)이므로, 출력은 **인덱스를 거꾸로** 돌며 한다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

input = stdin.readline
m,n = map(int, input().split())

def solv():
    worm = [1]*(2*m-1)
    for _ in range(n):
        a,b,c = map(int, input().split())
        for idx in range(a,a+b):
            worm[idx] += 1
        for idx in range(a+b,2*m-1):
            worm[idx] += 2

    for idx in range(m-1,-1,-1):
        print(*([worm[idx]]+worm[m:]))
solv()
```

<br>

### 💾 느낀점

M×M을 N일 동안 전부 갱신하면 늦는 문제인데, **테두리만 알면 나머지가 결정된다**는 성질이 전부를 줄여 줬다.
입력이 감소하지 않는다는 조건이 그 성질의 근거라서, 조건을 흘려 읽었다면 접근 자체를 못 찾았을 것 같다.
