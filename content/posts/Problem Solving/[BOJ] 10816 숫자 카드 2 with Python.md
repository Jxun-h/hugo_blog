---
author: ["Jxun-h"]
title: "[BOJ] 10816 숫자 카드 2 with Python"
date: "2026-12-08 09:44:00+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "이분 탐색", "정렬", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/10816" target="_blank">BOJ 10816 숫자 카드 2</a>

<br>

### 💡 조건

1.  상근이는 숫자 카드 N개를 가지고 있다. 정수 M개가 주어졌을 때 **이 수가 적힌 숫자 카드를 몇 개 가지고 있는지** 구한다.

2.  첫째 줄에 숫자 카드의 개수 N(1 ≤ N ≤ 500,000)이 주어지고, 둘째 줄에 카드에 적힌 정수가 주어진다.

3.  셋째 줄에 M(1 ≤ M ≤ 500,000)이 주어지고, 넷째 줄에 구해야 할 M개의 정수가 주어진다.

4.  모든 수는 -10,000,000 이상 10,000,000 이하이다.

5.  M개의 수에 대해 각각 몇 개 가지고 있는지를 **공백으로 구분해** 출력한다.

6.  **이분 탐색, 정렬 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
10
6 3 2 10 10 10 -10 -10 7 3
8
10 9 -5 2 3 4 5 -10
```

#### 실행결과 1

```py
3 0 0 1 2 0 0 2
```

<br>

### ⌨️ 문제 풀이

1.  "있는지"가 아니라 **"몇 개 있는지"** 를 묻는다. 그래서 단순 이분 탐색으로는 부족하다.

2.  정렬된 배열에서 같은 값은 **연속으로 모여 있다.**  
    그러니 **그 값이 시작하는 위치와 끝나는 위치의 차이**가 개수다.

3.  `bisect_left` 는 그 값이 **들어갈 수 있는 가장 왼쪽 위치**를 돌려준다.

4.  `bisect_right` 는 **가장 오른쪽 위치**를 돌려준다.

5.  둘의 차이가 곧 개수다.

    ```py
    def binary(arr, i):
        r = bisect_right(arr, i)
        l = bisect_left(arr, i)
        return r - l
    ```

6.  값이 없으면 두 값이 같아져 0이 나온다. 따로 처리할 필요가 없다.

7.  카드를 받으면서 바로 정렬해 둔다. 이분 탐색의 전제다.

    ```py
    n, arr = int(stdin.readline()), sorted(list(map(int, stdin.readline().split())))
    ```

8.  N log N 정렬 한 번에 질의마다 log N 이라 전체가 가볍다.

9.  `Counter` 로 세어도 되지만, 이 문제의 의도는 **upper bound 와 lower bound 를 구분해 쓰는 것**인 것 같다.

<br>

### 🖥 소스 코드

```py
from sys import stdin
from bisect import bisect_left, bisect_right


def binary(arr, i):
    r = bisect_right(arr, i)
    l = bisect_left(arr, i)
    return r - l


n, arr = int(stdin.readline()), sorted(list(map(int, stdin.readline().split())))
m, krr = int(stdin.readline()), list(map(int, stdin.readline().split()))

for i in krr:
    print(binary(arr, i))
```

<br>

### 💾 느낀점

1.  **`bisect_left` 와 `bisect_right` 의 차이**를 확실히 익힌 문제였다.  
    이름만 봐서는 헷갈리는데, "같은 값의 왼쪽 끝"과 "오른쪽 끝"이라고 외우니 정리가 됐다.

2.  두 값을 빼면 개수가 나온다는 게 깔끔했다.  
    값이 없을 때 0이 나오는 것도 따로 처리할 필요가 없어서 좋았다.

3.  파이썬이라면 `Counter` 가 더 빠르고 짧다.  
    그래도 이분 탐색으로 푸는 게 문제의 의도라 그대로 갔다.

4.  출력을 공백으로 구분하라고 했는데 줄바꿈으로 찍어도 통과했다.  
    BOJ 가 공백 종류를 가리지 않는 덕분이다.
