---
author: ["Jxun-h"]
title: "[BOJ] 2947 나무 조각 with Python"
date: "2026-12-15 18:05:10+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "구현", "정렬", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/2947" target="_blank">BOJ 2947 나무 조각</a>

<br>

### 💡 조건

1.  1부터 5까지 쓰인 나무 조각 다섯 개의 순서가 주어진다.

2.  앞에서부터 **이웃한 두 조각을 비교해 앞이 더 크면 자리를 바꾼다.** 끝까지 가면 처음으로 돌아간다.

3.  순서가 1, 2, 3, 4, 5가 될 때까지 반복하며, **자리를 바꿀 때마다** 그때의 순서를 출력한다.

4.  **구현, 정렬 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
2 1 5 3 4
```

#### 실행결과 1

```py
1 2 5 3 4
1 2 3 5 4
1 2 3 4 5
```

#### 예제 2

```py
2 3 4 5 1
```

#### 실행결과 2

```py
2 3 4 1 5
2 3 1 4 5
2 1 3 4 5
1 2 3 4 5
```

<br>

### ⌨️ 문제 풀이

1.  문제에서 설명한 절차가 그대로 **버블 정렬**이다. 과정을 출력하라는 것이 다를 뿐이다.

2.  이웃한 두 칸을 비교해 앞이 크면 바꾸고, **바꾼 직후에 전체를 출력**한다.

    ```py
    if arr[i] > arr[i + 1]:
        arr[i], arr[i + 1] = arr[i + 1], arr[i]
        print(*arr)
    ```

3.  한 바퀴를 돈 뒤 정렬이 끝났는지 확인하고, 끝났으면 멈춘다.

    ```py
    if ans == arr:
        break
    ```

4.  이미 정렬된 상태로 들어오면 한 번도 바꾸지 않고 바로 멈추므로 아무것도 출력하지 않는다.

5.  파이썬은 `a, b = b, a` 로 임시 변수 없이 자리를 바꿀 수 있다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

arr = list(map(int, stdin.readline().split()))
ans = [1, 2, 3, 4, 5]
l = len(arr)

while 1:
    for i in range(l - 1):
        if arr[i] > arr[i + 1]:
            arr[i], arr[i + 1] = arr[i + 1], arr[i]
            print(*arr)

    if ans == arr:
        break
```

<br>

### 💾 느낀점

정렬 결과가 아니라 과정을 출력하는 문제라, 바꾸는 자리에 출력을 끼워 넣는 것이 전부였다.
문제 설명을 그대로 옮겨 적으면 되는 유형이라 알고리즘 이름을 몰라도 풀 수 있게 돼 있었다.
