---
author: ["Jxun-h"]
title: "[BOJ] 17224 APC는 왜 서브태스크 대회가 되었을까 with Python"
date: "2026-12-08 19:48:00+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "그리디 알고리즘", "정렬", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/17224" target="_blank">BOJ 17224 APC는 왜 서브태스크 대회가 되었을까?</a>

<br>

### 💡 조건

1.  문제가 N개 있고 각 문제에는 **쉬운 버전 난이도 sub1**과 **어려운 버전 난이도 sub2**가 있다(sub1 ≤ sub2).

2.  현정이의 역량은 L이고, 난이도가 **L 이하인 버전만** 풀 수 있다.
    어려운 버전까지 풀면 **140점**, 쉬운 버전만 풀면 **100점**이다.

3.  대회 중에 풀 수 있는 문제는 **최대 K개**다.

4.  얻을 수 있는 점수의 최댓값을 출력한다. N은 100 이하, L과 난이도는 50 이하이다.

5.  **그리디 알고리즘, 정렬 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
4 8 4
1 8
4 5
6 20
9 12
```

#### 실행결과 1

```py
380
```

#### 예제 2

```py
8 7 5
1 3
2 5
3 5
4 8
5 8
6 9
6 7
7 10
```

#### 실행결과 2

```py
660
```

#### 예제 3

```py
8 9 5
1 8
3 10
4 5
5 20
7 12
8 15
9 50
14 14
```

#### 실행결과 3

```py
580
```

<br>

### ⌨️ 문제 풀이

1.  풀 수 있는 문제 수가 K개로 묶여 있으니, **점수가 큰 문제부터** 채우면 된다.
    즉 140점짜리(어려운 버전까지 풀리는 문제)를 먼저 전부 담고, 자리가 남으면 100점짜리로 채운다.

2.  `sub2` 를 기준으로 정렬하면 어려운 버전이 풀리는 문제들이 자연히 앞으로 모인다.

    ```py
    arr.sort(key=lambda x: (x[1], x[0]))
    ```

3.  앞에서부터 보며 두 버전 모두 L 이하면 140점, 쉬운 쪽만 L 이하면 100점을 더하고 K를 하나 줄인다.

    ```py
    if arr[i][1] <= l and arr[i][0] <= l:
        ans += 140
        k -= 1

    elif arr[i][1] > l and arr[i][0] <= l:
        ans += 100
        k -= 1
    ```

4.  쉬운 버전조차 못 푸는 문제는 **K를 쓰지 않는다.** 그냥 지나간다.

5.  K가 0이 되면 더 풀 수 없으므로 반복을 멈춘다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

n, l, k = map(int, stdin.readline().split())
arr = []
for _ in range(n):
    arr.append(list(map(int, stdin.readline().split())))

arr.sort(key=lambda x: (x[1], x[0]))

ans = 0

for i in range(n):
    if k == 0:
        break

    if arr[i][1] <= l and arr[i][0] <= l:
        ans += 140
        k -= 1

    elif arr[i][1] > l and arr[i][0] <= l:
        ans += 100
        k -= 1

print(ans)
```

<br>

### 💾 느낀점

지문이 길고 농담이 많아서 조건을 뽑아내는 데 시간이 더 걸렸다.
정리하고 나면 "비싼 것부터 K개"라는 아주 익숙한 모양이었다.
