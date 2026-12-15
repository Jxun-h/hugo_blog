---
author: ["Jxun-h"]
title: "[BOJ] 2292 벌집 with Python"
date: "2026-12-15 20:15:25+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "수학", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/2292" target="_blank">BOJ 2292 벌집</a>

<br>

### 💡 조건

1.  벌집 방에 중앙 1부터 시계 방향으로 번호가 매겨져 있다.

2.  중앙에서 **N번 방까지 지나는 방의 최소 개수**를 출력한다. 시작과 끝을 포함한다.

3.  N은 10억 이하다.

4.  **수학 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
13
```

#### 실행결과 1

```py
3
```

<br>

### ⌨️ 문제 풀이

1.  벌집은 **층마다 방의 개수가 6씩 늘어난다.**
    1층은 1개, 2층은 6개, 3층은 12개 하는 식이다.

2.  층마다 번호 구간이 정해지므로, N이 **몇 번째 층 구간에 들어가는지** 찾으면 된다.

    ```py
    start, end = 2, 7
    p1, p2 = 6, 12
    while 1:
        if start <= n <= end:
            print(cnt + 1)
    ```

3.  구간의 시작과 끝을 층마다 갱신하며 올라간다. 지나는 방의 수가 곧 층 번호다.

4.  N이 1이면 중앙이므로 1을 출력한다.

5.  층마다 방이 6씩 늘어나므로 **층 수는 N의 제곱근 수준**이다.
    N이 10억이어도 반복이 2만 번 정도로 끝난다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

n = int(stdin.readline())
cnt = 1
if n == 1:
    print(cnt)
else:
    start, end = 2, 7
    p1, p2 = 6, 12

    while 1:
        if start <= n <= end:
            print(cnt + 1)
            break

        cnt += 1
        start += p1
        end += p2
        p1 += 6
        p2 += 6
```

<br>

### 💾 느낀점

벌집 번호가 층마다 6의 배수로 늘어난다는 규칙을 찾으면 구간 찾기 문제가 된다.
구간을 식으로 풀면 제곱근 계산으로 한 번에 구할 수도 있지만, 층을 올라가며 세도 충분히 빨랐다.
