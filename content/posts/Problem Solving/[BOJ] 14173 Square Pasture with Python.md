---
author: ["Jxun-h"]
title: "[BOJ] 14173 Square Pasture with Python"
date: "2026-12-15 19:26:05+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "수학", "기하학", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/14173" target="_blank">BOJ 14173 Square Pasture</a>

<br>

### 💡 조건

1.  겹치지 않는 **직사각형 두 개**가 주어진다.

2.  둘을 모두 덮는 **가장 작은 정사각형**의 넓이를 출력한다.

3.  정사각형의 변은 축에 평행하다.

4.  **수학, 기하 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
6 6 8 8
1 8 4 9
```

#### 실행결과 1

```py
49
```

<br>

### ⌨️ 문제 풀이

1.  두 직사각형을 모두 덮으려면 **네 점의 x 범위와 y 범위**를 모두 포함해야 한다.

2.  가로로 필요한 길이는 `max(x) - min(x)`, 세로로 필요한 길이는 `max(y) - min(y)` 다.

3.  정사각형이므로 **둘 중 더 큰 쪽**을 한 변으로 삼아야 한다.

    ```py
    print(max([tmpx, tmpy]) ** 2)
    ```

4.  넓이는 한 변의 제곱이다.

5.  두 직사각형이 겹치지 않는다는 조건은 있지만, **이 풀이에는 영향을 주지 않는다.**
    어느 경우든 바깥 범위만 보면 된다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

x1, y1, x2, y2 = map(int, stdin.readline().split())
x3, y3, x4, y4 = map(int, stdin.readline().split())
x = [x1, x2, x3, x4]
y = [y1, y2, y3, y4]
tmpx = max(x) - min(x)
tmpy = max(y) - min(y)
print(max([tmpx, tmpy]) ** 2)
```

<br>

### 💾 느낀점

포함하는 가장 작은 직사각형을 구한 뒤 정사각형으로 키우는 두 단계로 보면 간단했다.
앞서 푼 9063(대지)과 같은 접근이고, 정사각형 조건 하나가 더 붙은 형태였다.
