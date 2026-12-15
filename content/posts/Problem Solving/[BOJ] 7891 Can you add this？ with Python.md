---
author: ["Jxun-h"]
title: "[BOJ] 7891 Can you add this？ with Python"
date: "2026-12-15 18:46:20+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "구현", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/7891" target="_blank">BOJ 7891 Can you add this?</a>

<br>

### 💡 조건

1.  테스트 케이스 수 t가 주어지고, 각 줄에 **두 정수**가 주어진다.

2.  각 줄의 **두 수의 합**을 출력한다.

3.  t는 100 이하, 수는 절댓값이 10억 이하다.

4.  **구현 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
4
-100 100
2 3
0 110101
-1000000000 1
```

#### 실행결과 1

```py
0
5
110101
-999999999
```

<br>

### ⌨️ 문제 풀이

1.  줄마다 두 수를 읽어 더하면 된다.
    두 개뿐이라 `sum` 으로 한 번에 더했다.

    ```py
    print(sum(list(map(int, stdin.readline().split()))))
    ```

2.  수의 범위가 ±10억이라 합이 20억까지 간다.
    C나 자바였다면 자료형을 신경 써야 하지만 **파이썬은 그대로 둬도 된다.**

3.  테스트 케이스 수만큼 돌며 줄마다 출력한다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

for _ in range(int(stdin.readline())):
    print(sum(list(map(int, stdin.readline().split()))))
```

<br>

### 💾 느낀점

A+B의 여러 줄 버전이라 풀이랄 것이 없지만, 범위가 넓어 자료형을 떠올리게 되는 문제였다.
파이썬에서는 늘 그렇듯 신경 쓸 것이 없어서, 다른 언어로 옮길 때만 기억해 두면 된다.
