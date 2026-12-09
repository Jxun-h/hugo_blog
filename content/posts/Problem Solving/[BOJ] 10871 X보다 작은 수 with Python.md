---
author: ["Jxun-h"]
title: "[BOJ] 10871 X보다 작은 수 with Python"
date: "2026-12-09 11:17:15+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "구현", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/10871" target="_blank">BOJ 10871 X보다 작은 수</a>

<br>

### 💡 조건

1.  정수 N개로 이루어진 수열 A와 정수 X가 주어진다.

2.  A에서 **X보다 작은 수**를 입력받은 순서대로 출력한다.

3.  1 ≤ N, X ≤ 10,000 이고 X보다 작은 수가 적어도 하나 있다.

4.  **구현 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
10 5
1 10 4 9 2 3 8 5 7 6
```

#### 실행결과 1

```py
1 4 2 3
```

<br>

### ⌨️ 문제 풀이

1.  수열을 돌면서 조건에 맞는 값만 출력하면 된다.

2.  순서를 바꾸면 안 되므로 **정렬하거나 모아 두지 않고** 그대로 흘려보낸다.

    ```py
    for i in list(map(int, stdin.readline().split())):
        if m > i:
            print(i, end=' ')
    ```

3.  `end=' '` 로 공백을 구분자로 쓰면 한 줄에 이어서 출력된다.

4.  조건이 "X보다 작은"이므로 등호를 넣으면 안 된다.

5.  적어도 하나는 있다고 보장돼 있어 빈 출력을 걱정할 필요가 없다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

n, m = map(int, stdin.readline().split())
for i in list(map(int, stdin.readline().split())):
    if m > i:
        print(i, end=' ')
```

<br>

### 💾 느낀점

조건에 맞는 값만 걸러 내는 가장 기본적인 형태의 문제였다.
결과를 리스트에 모았다가 한 번에 출력해도 되지만, 순서가 그대로이므로 바로 내보내는 쪽이 짧았다.
