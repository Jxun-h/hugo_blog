---
author: ["Jxun-h"]
title: "[BOJ] 1181 단어 정렬 with Python"
date: "2026-12-09 08:32:00+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "정렬", "문자열", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/1181" target="_blank">BOJ 1181 단어 정렬</a>

<br>

### 💡 조건

1.  알파벳 소문자로 이루어진 N개의 단어를 **길이가 짧은 것부터**, 길이가 같으면 **사전 순으로** 정렬한다.

2.  **중복된 단어는 하나만** 남긴다.

3.  N은 20,000 이하이고 단어의 길이는 50을 넘지 않는다.

4.  **정렬, 문자열 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
13
but
i
wont
hesitate
no
more
no
more
it
cannot
wait
im
yours
```

#### 실행결과 1

```py
i
im
it
no
but
more
wait
wont
yours
cannot
hesitate
```

<br>

### ⌨️ 문제 풀이

1.  중복 제거는 `set` 에 담는 것으로 끝난다.

2.  정렬 기준이 두 개지만 **튜플 하나**로 묶으면 한 번에 처리된다.
    `(길이, 단어)` 로 비교하면 길이가 먼저 보이고, 같을 때 사전 순으로 넘어간다.

    ```py
    arr.add((l, s))
    ...
    arr.sort(key=lambda x: (x[0], x[1]))
    ```

3.  코드는 `(길이, 단어)` 튜플 자체를 `set` 에 넣었다.
    길이는 단어에서 바로 나오는 값이라 같은 단어는 같은 튜플이 되어 중복이 제거된다.

4.  출력은 단어만 한 줄씩 찍는다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

arr = set()
for i in range(int(stdin.readline())):
    s = stdin.readline().rstrip()
    l = len(s)
    arr.add((l, s))

arr = list(arr)
arr.sort(key=lambda x: (x[0], x[1]))
for l, s in arr:
    print(s)
```

<br>

### 💾 느낀점

파이썬에서 정렬 기준이 여러 개일 때 튜플로 묶는 방법을 연습하기 좋은 문제였다.
비교 순서가 곧 튜플의 순서라는 점만 기억하면 된다.
