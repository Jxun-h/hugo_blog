---
author: ["Jxun-h"]
title: "[BOJ] 2997 네 번째 수 with Python"
date: "2026-12-15 18:05:30+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "구현", "수학", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/2997" target="_blank">BOJ 2997 네 번째 수</a>

<br>

### 💡 조건

1.  등차수열을 이루는 정수 4개 중 **3개**가 주어진다.

2.  순서는 섞여 있을 수 있다.

3.  **까먹은 나머지 한 수**를 출력한다.

4.  수는 -100 이상 100 이하이고, 정답이 여러 개면 아무거나 출력해도 된다.

5.  **구현, 수학 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
4 6 8
```

#### 실행결과 1

```py
10
```

#### 예제 2

```py
10 1 4
```

#### 실행결과 2

```py
7
```

<br>

### ⌨️ 문제 풀이

1.  먼저 세 수를 **정렬**해 두면 간격을 비교할 수 있다.

2.  두 간격이 다르면, **넓은 쪽 사이에 빠진 수**가 있다.
    좁은 간격이 진짜 공차이므로 그 값을 이용해 빠진 수를 구한다.

    ```py
    if arr[1] - arr[0] > arr[2] - arr[1]:
        print((arr[0] + arr[2] - arr[1]))
    else:
        print((arr[1] + arr[1] - arr[0]))
    ```

3.  두 간격이 같으면 세 수가 이미 연속된 항이므로, 빠진 수는 **양 끝 바깥**에 있다.
    아무거나 출력해도 되므로 뒤쪽에 이어 붙였다.

    ```py
    print((arr[2] + arr[1] - arr[0]))
    ```

4.  앞쪽에 붙이는 `arr[0] - 공차` 도 정답이다.

5.  공차가 0인 경우도 간격이 같은 쪽으로 처리되어 같은 수가 답이 된다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

arr = sorted(list(map(int, stdin.readline().rstrip().split())))

if (arr[1] - arr[0]) != (arr[2] - arr[1]):

    if arr[1] - arr[0] > arr[2] - arr[1]:
        print((arr[0] + arr[2] - arr[1]))
    else:
        print((arr[1] + arr[1] - arr[0]))

else:
    print((arr[2] + arr[1] - arr[0]))
```

<br>

### 💾 느낀점

정렬해 두고 간격 두 개만 비교하면 경우가 두 갈래로 정리되는 문제였다.
정답이 여러 개여도 된다는 조건 덕분에 양 끝 중 어디에 붙일지 고민할 필요가 없었다.
