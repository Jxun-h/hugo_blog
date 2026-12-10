---
author: ["Jxun-h"]
title: "[BOJ] 15923 욱제는 건축왕이야!! with Python"
date: "2026-12-10 09:35:05+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "구현", "기하", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/15923" target="_blank">BOJ 15923 욱제는 건축왕이야!!</a>

<br>

### 💡 조건

1.  꼭짓점의 개수 N이 주어진다. (4 ≤ N ≤ 20)

2.  이어서 꼭짓점의 좌표가 **순서대로** 주어지고, i번째와 i+1번째를 잇는 선분으로 도형이 만들어진다.

3.  마지막 좌표는 첫 좌표와 이어진다. 모든 선분은 **격자에 맞는 수평선 또는 수직선**이다.

4.  이 도형의 **둘레**를 출력한다.

5.  **구현, 기하 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
4
10 10
10 40
40 40
40 10
```

#### 실행결과 1

```py
120
```

#### 예제 2

```py
8
0 0
6 0
6 6
4 6
4 8
2 8
2 6
0 6
```

#### 실행결과 2

```py
28
```

<br>

### ⌨️ 문제 풀이

1.  모든 선분이 가로 또는 세로이므로, 이웃한 두 점 사이의 거리는 **x 차이와 y 차이 중 하나만** 0이 아니다.

2.  그래서 두 점의 좌표 합의 차이로 길이를 구할 수 있다.

    ```py
    result += abs(x + y - a - b)
    ```

3.  가로 선분이면 y가 같아 식이 `|x - a|` 가 되고, 세로 선분이면 x가 같아 `|y - b|` 가 된다.

4.  마지막 점과 첫 점을 잇는 선분도 같은 방식으로 더해야 도형이 닫힌다.
    그래서 시작 좌표를 따로 보관해 두었다.

5.  꼭짓점이 20개까지라 한 번 훑는 것으로 끝난다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

n = int(stdin.readline().rstrip())
x, y = map(int, stdin.readline().rstrip().split())
sx, sy = x, y
result = 0

for step in range(1, n):
    a, b = map(int, stdin.readline().rstrip().split())

    result += abs(x + y - a - b)
    x, y = a, b

result += abs(x + y - sx - sy)

print(result)
```

<br>

### 💾 느낀점

좌표의 합으로 길이를 구하는 식은 처음 보면 이상하지만, 가로·세로뿐이라는 조건 덕분에 성립한다.
닫힌 도형이라 마지막 선분을 빼먹지 않는 것이 유일한 함정이었다.
