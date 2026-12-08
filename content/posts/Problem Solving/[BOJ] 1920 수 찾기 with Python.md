---
author: ["Jxun-h"]
title: "[BOJ] 1920 수 찾기 with Python"
date: "2026-12-08 09:24:00+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "이분 탐색", "정렬", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/1920" target="_blank">BOJ 1920 수 찾기</a>

<br>

### 💡 조건

1.  N개의 정수 A[1], A[2], …, A[N]이 주어져 있을 때, 이 안에 **X라는 정수가 존재하는지** 알아낸다.

2.  첫째 줄에 자연수 N(1 ≤ N ≤ 100,000)이 주어지고, 다음 줄에 N개의 정수가 주어진다.

3.  다음 줄에 M(1 ≤ M ≤ 100,000)이 주어지고, 다음 줄에 M개의 수가 주어진다.

4.  모든 정수의 범위는 **-2³¹ 이상 2³¹ 미만**이다.

5.  M개의 줄에 답을 출력한다. **존재하면 1, 존재하지 않으면 0** 을 출력한다.

6.  **이분 탐색, 정렬 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
5
4 1 5 2 3
5
1 3 7 9 5
```

#### 실행결과 1

```py
1
1
0
0
1
```

<br>

### ⌨️ 문제 풀이

1.  찾을 값이 10만 개이므로 하나하나 선형 탐색하면 10만 × 10만 = 100억 번이다. 당연히 안 된다.

2.  **배열을 한 번 정렬해 두고 이분 탐색**하면 질의마다 log N 번으로 끝난다.  
    전체가 10만 × 17 = 170만 번이다.

3.  정렬은 입력을 받으면서 바로 한다.

    ```py
    N = sorted(map(int, stdin.readline().split()))
    ```

4.  `binary(l, N, start, end)` 는 재귀로 짰다. 가운데를 보고 같으면 1, 작으면 왼쪽, 크면 오른쪽으로 간다.

    ```py
    m = (start + end) // 2
    if l == N[m]:
        return 1
    elif l < N[m]:
        return binary(l, N, start, m - 1)
    else:
        return binary(l, N, m + 1, end)
    ```

5.  `start > end` 가 되면 범위가 비었다는 뜻이라 0을 돌려준다. 이게 종료 조건이다.

6.  재귀 깊이는 log₂(100,000) ≈ 17 이라 한도를 걱정할 필요가 없다.

7.  입력이 크므로 `input()` 이 아니라 **`stdin.readline`** 을 쓴다.

8.  첫 줄의 N과 셋째 줄의 M은 사실 쓰지 않는다. 값을 전부 읽어 들이면 개수는 저절로 정해진다.

9.  `bisect` 를 써도 되지만 직접 짜 보는 게 이 문제의 의도인 것 같다.

<br>

### 🖥 소스 코드

```py
from sys import stdin, stdout

n = stdin.readline()
N = sorted(map(int, stdin.readline().split()))
m = stdin.readline()
M = map(int, stdin.readline().split())


def binary(l, N, start, end):
    if start > end:
        return 0
    m = (start + end) // 2
    if l == N[m]:
        return 1
    elif l < N[m]:
        return binary(l, N, start, m - 1)
    else:
        return binary(l, N, m + 1, end)


for l in M:
    start = 0
    end = len(N) - 1
    print(binary(l, N, start, end))
```

<br>

### 💾 느낀점

1.  **이분 탐색을 직접 짜 보는** 가장 기본적인 문제였다.  
    `bisect` 에 익숙해지기 전에 한 번은 손으로 써 봐야 한다고 느꼈다.

2.  종료 조건을 `start > end` 로 잡는 부분이 제일 헷갈린다.  
    범위가 역전되면 비었다는 뜻이라는 걸 그림으로 그려 보고 확인했다.

3.  정렬 비용이 N log N 이고 질의가 M log N 이라, 정렬 한 번이 전체를 좌우하지는 않는다.  
    "한 번 정리해 두고 여러 번 빠르게 묻는" 구조가 이 문제의 전부다.

4.  출력이 10만 줄이라 `print` 를 10만 번 부르는 게 걸렸는데, 그대로도 통과했다.
