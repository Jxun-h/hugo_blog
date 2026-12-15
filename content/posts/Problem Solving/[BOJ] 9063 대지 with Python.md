---
author: ["Jxun-h"]
title: "[BOJ] 9063 대지 with Python"
date: "2026-12-15 18:50:05+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "구현", "기하학", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/9063" target="_blank">BOJ 9063 대지</a>

<br>

### 💡 조건

1.  2차원 좌표로 점 N개가 주어진다. 같은 위치에 여러 점이 있을 수도 있다.

2.  **모든 점을 포함하면서 축에 평행한 가장 작은 직사각형**의 넓이를 출력한다.

3.  **구현, 기하 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
3
20 24
40 21
10 12
```

#### 실행결과 1

```py
360
```

#### 예제 2

```py
1
15 13
```

#### 실행결과 2

```py
0
```

#### 예제 3

```py
4
2 1
3 2
5 2
3 4
```

#### 실행결과 3

```py
9
```

<br>

### ⌨️ 문제 풀이

1.  축에 평행한 가장 작은 직사각형은 **x의 최솟값·최댓값, y의 최솟값·최댓값**으로 정해진다.

2.  x 기준으로 정렬해 양 끝을 가져오고, y 기준으로 다시 정렬해 양 끝을 가져왔다.

    ```py
    arr.sort(key=lambda x: (x[0], x[1]))
    x1, x2 = arr[0][0], arr[-1][0]
    ```

3.  넓이는 가로와 세로의 곱이다.

    ```py
    print(((x2 - x1) * (y2 - y1)))
    ```

4.  점들이 한 줄에 놓여 있으면 가로나 세로가 0이 되어 넓이도 0이다.
    문제의 두 번째 예제가 그 경우다.

5.  정렬하지 않고 `min`·`max` 로 바로 구하면 더 짧고 빠르다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

arr = []
for x in range(int(stdin.readline())):
    arr.append(list(map(int, stdin.readline().split())))

arr.sort(key=lambda x: (x[0], x[1]))
x1, x2 = arr[0][0], arr[-1][0]

arr.sort(key=lambda x: (x[1], x[0]))
y1, y2 = arr[0][1], arr[-1][1]

print(((x2 - x1) * (y2 - y1)))
```

<br>

### 💾 느낀점

가장 작은 포함 직사각형은 결국 좌표의 최솟값과 최댓값만 보면 된다는 점이 핵심이었다.
정렬로 양 끝을 집었는데, `min`·`max` 를 쓰면 정렬 자체가 필요 없었다.
