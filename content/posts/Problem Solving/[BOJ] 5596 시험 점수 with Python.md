---
author: ["Jxun-h"]
title: "[BOJ] 5596 시험 점수 with Python"
date: "2026-12-15 18:33:20+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "구현", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/5596" target="_blank">BOJ 5596 시험 점수</a>

<br>

### 💡 조건

1.  민국이와 만세의 **4과목 점수**가 각각 한 줄씩 주어진다.

2.  두 사람의 총점 중 **큰 값**을 출력한다.

3.  동점이면 민국이의 총점을 출력한다.

4.  **구현 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
100 80 70 60
80 70 80 90
```

#### 실행결과 1

```py
320
```

#### 예제 2

```py
100 80 70 60
80 70 60 100
```

#### 실행결과 2

```py
310
```

<br>

### ⌨️ 문제 풀이

1.  줄마다 네 점수를 받아 바로 더했다.

    ```py
    d = sum(list(map(int, stdin.readline().rstrip().split())))
    ```

2.  두 총점을 비교해 큰 쪽을 출력한다.

3.  동점이면 민국이의 총점을 출력하라고 했는데, 값이 같으므로 **어느 쪽을 찍어도 같다.**
    조건을 `>` 로 두면 동점일 때 자연히 `else` 로 간다.

4.  `max(d, m)` 한 줄로도 같은 결과가 나온다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

d = sum(list(map(int, stdin.readline().rstrip().split())))
m = sum(list(map(int, stdin.readline().rstrip().split())))

if d > m: print(d)
else: print(m)
```

<br>

### 💾 느낀점

동점 조건이 따로 적혀 있어서 한 번 더 생각했는데, 값이 같으니 결국 구분할 필요가 없었다.
문제의 조건이 코드에서 아무 일도 하지 않는 경우가 있다는 것을 보여 주는 문제였다.
