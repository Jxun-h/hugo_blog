---
author: ["Jxun-h"]
title: "[BOJ] 2863 이게 분수？ with Python"
date: "2026-12-15 17:58:25+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "구현", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/2863" target="_blank">BOJ 2863 이게 분수?</a>

<br>

### 💡 조건

1.  양의 정수 A, B, C, D로 이루어진 **2×2 표**가 주어진다.

2.  표의 값은 **A/C + B/D** 이고, 표를 시계 방향으로 90도씩 돌릴 수 있다.

3.  표의 값이 **최대가 되게 하려면 몇 번 돌려야 하는지** 출력한다.

4.  답이 여럿이면 **가장 작은 횟수**를 출력한다. 모든 수는 100 이하의 양의 정수다.

5.  **구현 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
1 2
3 4
```

#### 실행결과 1

```py
2
```

#### 예제 2

```py
5 9
7 2
```

#### 실행결과 2

```py
0
```

#### 예제 3

```py
41 99
100 13
```

#### 실행결과 3

```py
1
```

<br>

### ⌨️ 문제 풀이

1.  2×2 표를 돌리는 경우는 **0·1·2·3번, 네 가지**뿐이다. 모두 계산해 보면 된다.

2.  돌릴 때마다 값을 구해 리스트에 담았다.

    ```py
    m.append((arr[0][0] / arr[1][0]) + (arr[0][1] / arr[1][1]))
    ```

3.  시계 방향으로 90도 돌리면 `A B / C D` 가 `C A / D B` 가 된다.
    변수 하나를 임시로 빼 두고 네 칸을 차례로 밀어 넣었다.

4.  답은 값이 가장 큰 경우의 **돌린 횟수**이므로 `index` 로 위치를 찾는다.

    ```py
    print(m.index(max(m)))
    ```

5.  `index` 는 **같은 값이 여럿이면 가장 앞의 것**을 돌려준다.
    횟수가 가장 작은 쪽을 출력하라는 조건과 그대로 맞는다.

6.  나눗셈이라 실수 비교가 되지만, 수가 100 이하라 값이 어긋날 만큼 커지지 않는다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

arr = []

for step in range(2):
    arr.append(list(map(int, stdin.readline().rstrip().split())))

m = []
for step in range(4):
    m.append((arr[0][0] / arr[1][0]) + (arr[0][1] / arr[1][1]))

    tmp = arr[1][0]
    arr[1][0] = arr[1][1]
    arr[1][1] = arr[0][1]
    arr[0][1] = arr[0][0]
    arr[0][0] = tmp

print(m.index(max(m)))
```

<br>

### 💾 느낀점

경우가 네 가지뿐이라 전부 해 보는 것이 가장 확실했다.
`index` 가 첫 번째 위치를 돌려준다는 성질이 "가장 작은 값을 출력" 조건과 맞아떨어져 따로 처리할 것이 없었다.
