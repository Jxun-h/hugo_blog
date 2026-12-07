---
author: ["Jxun-h"]
title: "[BOJ] 11660 구간 합 구하기 5 with Python"
date: "2026-12-07 06:20:00+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "누적합", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/11660" target="_blank">BOJ 11660 구간 합 구하기 5</a>

<br>

### 💡 조건

1.  N×N개의 수가 N×N 크기의 표에 채워져 있다.

2.  **(x1, y1)부터 (x2, y2)까지의 합**을 구하는 문제.  
    (x, y)는 x행 y열을 의미한다.

3.  첫째 줄에 표의 크기 N과 합을 구해야 하는 횟수 M이 주어진다.  
    둘째 줄부터 N개의 줄에 표에 채워져 있는 수가 주어진다.

4.  그 다음 M개의 줄에는 네 개의 정수 x1, y1, x2, y2 가 주어진다.

5.  **누적합 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제

```py
4 3
1 2 3 4
2 3 4 5
3 4 5 6
4 5 6 7
2 2 3 4
3 4 3 4
1 1 4 4
```

#### 실행결과

```py
27
6
64
```

<br>

### ⌨️ 문제 풀이

1.  질의마다 직접 더하면 한 번에 N<sup>2</sup> 이 걸리고 질의가 많으면 감당이 안 된다.  
    **2차원 누적합**을 미리 만들어두면 질의마다 덧셈 네 번으로 끝난다.

2.  `psum[i][j]` 를 **(1,1)부터 (i,j)까지의 합**으로 둔다.  
    위쪽 사각형과 왼쪽 사각형을 더하면 **왼쪽 위가 두 번 더해지므로 한 번 빼준다.**

    ```py
    psum[i][j] = psum[i-1][j] + psum[i][j-1] - psum[i-1][j-1] + arr[i-1][j-1]
    ```

3.  질의는 그 반대로 생각하면 된다.  
    전체에서 **위쪽 띠와 왼쪽 띠를 빼고, 두 번 뺀 왼쪽 위를 다시 더한다.**

    ```py
    답 = psum[x2][y2] - psum[x2][y1-1] - psum[x1-1][y2] + psum[x1-1][y1-1]
    ```

4.  인덱스를 1부터 쓰려고 `psum` 을 한 칸씩 크게 잡고 0으로 채웠다.  
    `x1` 이나 `y1` 이 1이어도 `psum[0][...]` 이 0이라 그대로 맞는다.

5.  입력 표 `arr` 은 0부터 시작하므로 `arr[i-1][j-1]` 로 한 칸 당겨 읽는다.

6.  마지막 예제처럼 표 전체를 묻는 경우도 같은 식으로 한 번에 나온다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

n, m = map(int, stdin.readline().split())
arr = []
psum = [[0] * (n + 1) for _ in range(n + 1)]
for i in range(n):
    arr.append(list(map(int, stdin.readline().split())))

for i in range(1, n + 1):
    for j in range(1, n + 1):
        psum[i][j] = psum[i-1][j] + psum[i][j-1] - psum[i-1][j-1] + arr[i-1][j-1]

for _ in range(m):
    x1, y1, x2, y2 = map(int, stdin.readline().split())
    print(psum[x2][y2] - psum[x2][y1-1] - psum[x1-1][y2] + psum[x1-1][y1-1])
```

<br>

### 💾 느낀점

1.  **포함-배제를 두 번 쓰는 것**이 2차원 누적합의 전부였다.  
    만들 때 한 번 빼고, 꺼낼 때 한 번 더하는 대칭이 보기 좋다.

2.  왼쪽 위를 왜 빼고 왜 다시 더하는지는 **사각형 네 개를 그려보면 바로 보인다.**  
    식만 외우면 부호를 헷갈리기 쉬워서 그림으로 기억하는 게 나았다.

3.  인덱스를 1부터 쓰도록 표를 한 칸 크게 잡는 방식은 누적합에서 거의 필수인 것 같다.  
    [1749번 점수따먹기](/posts/problem-solving/boj-1749-%EC%A0%90%EC%88%98%EB%94%B0%EB%A8%B9%EA%B8%B0-with-python/)에서도 같은 방법을 썼다.
