---
author: ["Jxun-h"]
title: "[BOJ] 2110 공유기 설치 with Python"
date: "2026-12-08 09:26:00+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "이분 탐색", "매개 변수 탐색", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/2110" target="_blank">BOJ 2110 공유기 설치</a>

<br>

### 💡 조건

1.  도현이의 집 N개가 수직선 위에 있다. 각각의 집의 좌표는 x₁, …, x_N 이고 같은 좌표를 가지는 일은 없다.

2.  집에 **공유기 C개**를 설치하려고 한다. 한 집에는 공유기를 하나만 설치할 수 있다.

3.  **가장 인접한 두 공유기 사이의 거리를 가능한 크게** 하여 설치하려고 한다.

4.  첫째 줄에 집의 개수 N (2 ≤ N ≤ 200,000)과 공유기의 개수 C (2 ≤ C ≤ N)가 주어진다.

5.  둘째 줄부터 N개의 줄에 집의 좌표 xᵢ (0 ≤ xᵢ ≤ 1,000,000,000)가 주어진다.

6.  첫째 줄에 **가장 인접한 두 공유기 사이의 최대 거리**를 출력한다.

7.  **이분 탐색, 매개 변수 탐색 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
5 3
1
2
8
4
9
```

#### 실행결과 1

```py
3
```

<br>

### ⌨️ 문제 풀이

1.  **"최소 거리를 최대로"** 라는 문장이 매개 변수 탐색 신호다.  
    답을 직접 구하지 않고 "거리 mid 를 보장하며 C개를 놓을 수 있나"를 묻는다.

2.  mid 가 커질수록 놓을 수 있는 개수가 줄어든다. 이 단조성 덕분에 이분 탐색이 성립한다.

3.  집 좌표를 먼저 **정렬**한다. 수직선 위의 순서가 있어야 간격을 잴 수 있다.

4.  `mid` 가 주어졌을 때 놓을 수 있는 개수는 **탐욕적으로** 센다.  
    첫 집에 놓고, 직전 공유기에서 mid 이상 떨어진 집이 나올 때마다 놓는다.

    ```py
    val = arr[0]
    cnt = 1
    for i in range(n):
        if arr[i] >= val + mid:
            val = arr[i]
            cnt += 1
    ```

5.  **왼쪽부터 가능한 한 빨리 놓는 것이 최적**이다. 늦게 놓으면 뒤에 놓을 자리가 줄어든다.

6.  센 개수가 C 이상이면 **더 벌려도 된다**는 뜻이라 `res` 에 기록하고 `start` 를 올린다.

    ```py
    if cnt >= c:
        start = mid + 1
        res = mid
    ```

7.  C보다 적으면 너무 벌린 것이라 `end` 를 내린다.

8.  탐색 범위는 0부터 가장 큰 좌표까지다. 간격의 최댓값을 넘지 않으므로 충분하다.

9.  N이 20만이고 이분 탐색이 30번이라 전체 600만 번이다.

<br>

### 🖥 소스 코드

```py
from sys import stdin


def solution(n, c, arr):

    arr.sort()

    start = 0
    end = arr[-1]
    res = 0

    while start <= end:
        mid = (start + end) // 2
        val = arr[0]
        cnt = 1

        for i in range(n):
            if arr[i] >= val + mid:
                val = arr[i]
                cnt += 1

        if cnt >= c:
            start = mid + 1
            res = mid

        else:
            end = mid - 1

    return res


n, c = map(int, stdin.readline().split())
print(solution(n, c, [int(stdin.readline()) for _ in range(n)]))
```

<br>

### 💾 느낀점

1.  매개 변수 탐색에서 **"판정 함수"가 탐욕 알고리즘**이라는 조합이 처음엔 낯설었다.  
    둘을 붙여 쓰는 패턴이 꽤 자주 나온다는 걸 알게 됐다.

2.  왼쪽부터 최대한 빨리 놓는 게 최적인 이유를 설명할 수 있어야 안심이 된다.  
    더 늦게 놓아서 이득 볼 일이 없다는 걸 생각하면 된다.

3.  `res` 에 기록해 두고 마지막에 출력하는 방식이 `end` 를 출력하는 것보다 헷갈리지 않았다.  
    경계 처리에서 실수할 여지가 줄어든다.

4.  집 좌표가 0부터 시작할 수 있어서 `start` 를 0으로 둔 것도 작은 포인트였다.
