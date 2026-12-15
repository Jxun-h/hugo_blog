---
author: ["Jxun-h"]
title: "[BOJ] 11320 삼각 무늬 - 1 with Python"
date: "2026-12-15 19:11:25+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "수학", "기하학", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/11320" target="_blank">BOJ 11320 삼각 무늬 - 1</a>

<br>

### 💡 조건

1.  11312와 **같은 문제**다. 한 변이 A인 정삼각형을 한 변이 B인 정삼각형으로 덮는다.

2.  A는 B로 나누어떨어지고, A와 B는 1,000 이하다.

3.  필요한 작은 정삼각형의 **최소 개수**를 출력한다.

4.  **수학, 기하 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
2
2 1
3 3
```

#### 실행결과 1

```py
4
1
```

<br>

### ⌨️ 문제 풀이

1.  답은 **(A / B)²** 이다. 11312와 같은 식이라 코드도 그대로 썼다.

2.  제출한 코드는 홀수(1, 3, 5, ...)를 줄마다 더해 가는 방식이다.

    ```py
    for x in range(1, a // b):
        result += g
        g += 2
    ```

3.  홀수를 k개 더한 값이 k²이므로 `(a // b) ** 2` 로 바로 써도 된다.

4.  두 문제는 범위만 다르고(이쪽이 더 작다) 내용이 같다.
    같은 풀이가 그대로 통한다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

for step in range(int(stdin.readline().rstrip())):
    a, b = map(int, stdin.readline().rstrip().split())
    g = 3
    result = 1

    for x in range(1, a // b):
        result += g
        g += 2

    print(result)
```

<br>

### 💾 느낀점

같은 문제가 번호만 다르게 올라와 있는 경우라, 앞서 쓴 코드를 그대로 냈다.
범위가 더 작아져 있어서 반복으로 더해 가는 방식도 여유 있게 통과했다.
