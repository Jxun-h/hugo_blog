---
author: ["Jxun-h"]
title: "[BOJ] 2564 경비원 with Python"
date: "2026-12-15 17:50:30+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "구현", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/2564" target="_blank">BOJ 2564 경비원</a>

<br>

### 💡 조건

1.  가로 w, 세로 h인 직사각형 블록의 **경계**에 상점들과 동근이가 있다.

2.  위치는 방향(1 북, 2 남, 3 서, 4 동)과 거리로 주어진다.
    북·남은 왼쪽 경계로부터, 동·서는 위쪽 경계로부터의 거리다.

3.  블록 가운데를 가로지를 수 없으므로 **경계를 따라** 돌아야 한다.

4.  동근이의 위치에서 각 상점까지 **최단 거리의 합**을 출력한다.

5.  **구현 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
10 5
3
1 4
3 2
2 8
2 3
```

#### 실행결과 1

```py
23
```

<br>

### ⌨️ 문제 풀이

1.  경계를 한 줄로 편다고 생각하면, 모든 위치를 **둘레 위의 한 값**으로 바꿀 수 있다.

2.  북쪽 변의 왼쪽 끝을 0으로 두고 시계 방향으로 재면 방향마다 식이 하나씩 나온다.

    ```py
    if x == 1:  return y                    # 북
    if x == 4:  return w + y                # 동
    if x == 2:  return w + h + w - y        # 남
    if x == 3:  return w + h + w + h - y    # 서
    ```

3.  두 위치의 차이가 **한쪽으로 도는 거리**이고,
    전체 둘레 `2 × (w + h)` 에서 그 값을 뺀 것이 **반대쪽으로 도는 거리**다.

4.  둘 중 작은 쪽이 최단 거리이므로 `min` 으로 고른다.

    ```py
    in_course = abs(course[-1] - course[i])
    out_course = 2 * (w + h) - in_course
    answer += min(in_course, out_course)
    ```

5.  동근이의 위치는 마지막 줄에 주어지므로 리스트의 끝(`course[-1]`)에 들어간다.

6.  상점의 위치나 동근이의 위치가 꼭짓점이 아니라는 조건 덕분에 경계 처리가 단순해진다.

<br>

### 🖥 소스 코드

```py
import sys

read = sys.stdin.readline


def get_distance(x, y):
    if x == 1:
        return y
    if x == 2:
        return w + h + w - y
    if x == 3:
        return w + h + w + h - y
    if x == 4:
        return w + y


w, h = map(int, read().split())
n = int(read())

course = []
for _ in range(n + 1):
    x, y = map(int, input().split())
    course.append(get_distance(x, y))

answer = 0

for i in range(n):
    in_course = abs(course[-1] - course[i])
    out_course = 2 * (w + h) - in_course
    answer += min(in_course, out_course)

print(answer)
```

<br>

### 💾 느낀점

2차원 좌표로 두고 네 방향을 따로 처리하려다가, 둘레를 한 줄로 펴는 방법을 떠올리고 나서 풀렸다.
좌표계를 바꾸는 것만으로 네 갈래 조건이 덧셈 하나로 줄어든다는 게 이 문제의 핵심이었다.
