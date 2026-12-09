---
author: ["Jxun-h"]
title: "[BOJ] 11651 좌표 정렬하기 2 with Python"
date: "2026-12-09 08:54:00+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "정렬", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/11651" target="_blank">BOJ 11651 좌표 정렬하기 2</a>

<br>

### 💡 조건

1.  2차원 평면 위의 점 N개를 **y좌표가 증가하는 순**으로,
    y가 같으면 **x좌표가 증가하는 순**으로 정렬해 출력한다.

2.  N은 100,000 이하이고 좌표의 절댓값은 100,000 이하의 정수다.
    위치가 같은 두 점은 없다.

3.  **정렬 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
5
0 4
1 2
1 -1
2 2
3 3
```

#### 실행결과 1

```py
1 -1
1 2
2 2
3 3
0 4
```

<br>

### ⌨️ 문제 풀이

1.  11650번과 입력도 출력도 같지만 **정렬 기준이 뒤집혀** 있다.
    y를 먼저 보기 때문에 기본 비교로는 안 된다.

2.  `key` 로 비교할 순서를 직접 만들어 준다.
    `(y, x)` 튜플을 만들면 y가 먼저, 같으면 x로 비교된다.

    ```py
    arr.sort(key=lambda x: (x[1], x[0]))
    ```

3.  출력은 원래 좌표 그대로 `print(*i)` 로 찍는다.
    정렬에 쓴 튜플은 비교용일 뿐 저장된 값을 바꾸지 않는다.

4.  11650번은 `sort()` 만으로 끝났고 이 문제는 `key` 가 필요하다.
    그 차이 하나가 두 문제를 가른다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

arr = []
for i in range(int(stdin.readline())):
    arr.append(list(map(int, stdin.readline().split())))

arr.sort(key=lambda x: (x[1], x[0]))
for i in arr:
    print(*i)
```

<br>

### 💾 느낀점

같은 문제를 기준만 바꿔 다시 내는 구성이라 `key` 의 쓰임이 또렷하게 보였다.
비교할 순서대로 튜플을 만들면 된다는 규칙만 기억하면 어떤 기준이든 대응할 수 있다.
