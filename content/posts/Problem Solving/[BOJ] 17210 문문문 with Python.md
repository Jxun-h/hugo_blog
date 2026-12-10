---
author: ["Jxun-h"]
title: "[BOJ] 17210 문문문 with Python"
date: "2026-12-10 09:52:20+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "구현", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/17210" target="_blank">BOJ 17210 문문문</a>

<br>

### 💡 조건

1.  문의 개수 N과, **첫 번째 문을 연 방법**(0은 밀기, 1은 당기기)이 주어진다. (2 ≤ N ≤ 2,500,000,000)

2.  **연속 두 번 같은 방법**으로 열 수 없다.

3.  **2의 배수 번째 문**은 모두 같은 방법이어야 하고, **3의 배수 번째 문**도 모두 같은 방법이어야 한다.

4.  두 번째 문부터 여는 방법을 한 줄에 하나씩 출력하고, 불가능하면 `Love is open door` 를 출력한다.

5.  **구현 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
4
0
```

#### 실행결과 1

```py
1
0
1
```

#### 예제 2

```py
10
1
```

#### 실행결과 2

```py
Love is open door
```

<br>

### ⌨️ 문제 풀이

1.  규칙을 따라가 보면 **6번째 문에서 모순**이 생긴다.
    6은 2의 배수이자 3의 배수인데, 2의 배수 자리와 3의 배수 자리의 방법이 서로 달라야 하기 때문이다.

2.  그래서 N이 6 이상이면 탈출이 불가능하다.

    ```py
    if n >= 6:
        print('Love is open door')
    ```

3.  N이 5 이하이면 연속으로 같은 방법만 피하면 되므로, **번갈아 가며** 출력하면 조건이 모두 지켜진다.

    ```py
    if method == 1:
        print(0)
        method = 0
    ```

4.  2의 배수 자리는 2와 4뿐이고 둘은 같은 값이 되며, 3의 배수 자리도 3 하나뿐이라 걸릴 것이 없다.

5.  두 번째 문부터 출력해야 하므로 반복을 `N-1`번 돈다.

6.  N이 25억까지지만, 6 이상이면 한 줄만 출력하고 끝나므로 크기가 문제되지 않는다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

n = int(stdin.readline().rstrip())
method = int(stdin.readline().rstrip())

if n >= 6:
    print('Love is open door')
else:
    for step in range(1, n):
        if method == 1:
            print(0)
            method = 0
        else:
            print(1)
            method = 1
```

<br>

### 💾 느낀점

입력 범위가 25억이라 겁먹었는데, 실제로는 6 이상이면 전부 불가능이라 출력이 한 줄로 끝나는 문제였다.
규칙이 어디서 충돌하는지 먼저 찾아보는 것이 범위를 보고 겁내는 것보다 빨랐다.
