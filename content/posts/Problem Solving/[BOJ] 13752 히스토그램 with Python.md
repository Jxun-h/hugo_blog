---
author: ["Jxun-h"]
title: "[BOJ] 13752 히스토그램 with Python"
date: "2026-12-09 17:24:35+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "구현", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/13752" target="_blank">BOJ 13752 히스토그램</a>

<br>

### 💡 조건

1.  첫 줄에 테스트 케이스의 개수 n이 주어진다. (1 ≤ n ≤ 100)

2.  다음 n개의 줄에 각 히스토그램의 크기 k가 주어진다. (1 ≤ k ≤ 80)

3.  각 테스트 케이스마다 **k개의 `=`** 를 한 줄로 출력한다. 사이에 공백은 없다.

4.  **구현 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
5
1
3
4
6
2
```

#### 실행결과 1

```py
=
===
====
======
==
```

#### 예제 2

```py
4
10
30
25
16
```

#### 실행결과 2

```py
==========
==============================
=========================
================
```

<br>

### ⌨️ 문제 풀이

1.  줄마다 `=` 를 k번 찍고 줄을 바꾸면 된다.

    ```py
    for hist in range(int(stdin.readline().rstrip())):
        print('=', end='')
    print()
    ```

2.  `end=''` 로 줄바꿈을 막고, 한 줄이 끝나면 빈 `print()` 로 줄을 바꾼다.

3.  `print('=' * k)` 한 줄로도 같은 결과가 나온다. 문자열 곱셈을 쓰면 반복문이 하나 줄어든다.

4.  k가 80까지라 출력량도 많지 않다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

for step in range(int(stdin.readline().rstrip())):
    for hist in range(int(stdin.readline().rstrip())):
        print('=', end='')
    print()
```

<br>

### 💾 느낀점

반복문으로 한 글자씩 찍었는데, 문자열 곱셈을 쓰면 더 짧아지는 형태였다.
입력을 줄 단위로 받아 바로 출력하는 구조라 따로 모아 둘 것이 없는 문제였다.
