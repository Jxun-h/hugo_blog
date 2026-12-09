---
author: ["Jxun-h"]
title: "[BOJ] 11650 좌표 정렬하기 with Python"
date: "2026-12-09 09:02:00+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "정렬", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/11650" target="_blank">BOJ 11650 좌표 정렬하기</a>

<br>

### 💡 조건

1.  2차원 평면 위의 점 N개를 **x좌표가 증가하는 순**으로,
    x가 같으면 **y좌표가 증가하는 순**으로 정렬해 출력한다.

2.  N은 100,000 이하이고 좌표의 절댓값은 100,000 이하의 정수다.
    위치가 같은 두 점은 없다.

3.  **정렬 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
5
3 4
1 1
1 -1
2 2
3 3
```

#### 실행결과 1

```py
1 -1
1 1
2 2
3 3
3 4
```

<br>

### ⌨️ 문제 풀이

1.  파이썬은 리스트나 튜플을 비교할 때 **앞 원소부터 차례로** 본다.
    그래서 `[x, y]` 를 그대로 정렬하면 x가 먼저, 같으면 y로 정렬된다.

    ```py
    arr.sort()
    ```

2.  `key` 를 따로 줄 필요가 없다. 문제의 정렬 기준이 **기본 비교와 똑같기** 때문이다.

3.  출력은 `print(*i)` 로 리스트를 풀어 공백으로 찍는다.

4.  10만 줄 입력도 0.3초 안쪽이었다. 읽는 쪽만 `stdin.readline` 으로 해 두면 충분하다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

arr = []
for i in range(int(stdin.readline())):
    arr.append(list(map(int, stdin.readline().split())))

arr.sort()
for i in arr:
    print(*i)
```

<br>

### 💾 느낀점

정렬 기준이 기본 비교와 같으면 `key` 가 아예 필요 없다는 걸 확인하는 문제였다.
반대로 기준이 조금이라도 다르면 `key` 를 써야 한다는 경계도 같이 잡혔다.
