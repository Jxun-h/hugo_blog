---
author: ["Jxun-h"]
title: "[BOJ] 1001 A-B with Python"
date: "2026-12-09 10:51:05+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "구현", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/1001" target="_blank">BOJ 1001 A-B</a>

<br>

### 💡 조건

1.  두 정수 A와 B를 입력받아 **A-B** 를 출력한다.

2.  A와 B는 0보다 크고 10보다 작다.

3.  **구현 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
3 2
```

#### 실행결과 1

```py
1
```

<br>

### ⌨️ 문제 풀이

1.  덧셈 문제와 입력 형식이 같으므로 받는 방법도 같다.

2.  다만 뺄셈은 **순서가 중요**해서 두 수를 각각 변수에 받아야 한다.

    ```py
    a, b = map(int, stdin.readline().split())
    print(a - b)
    ```

3.  `map` 의 결과를 변수 두 개에 나눠 받으면 조각의 개수와 변수의 개수가 맞아야 한다.

4.  `stdin.readline()` 은 `input()` 보다 빠른데, 입력이 많은 문제로 넘어가면 차이가 커진다.

5.  A와 B가 한 자리 수라 음수가 나와도 그대로 출력하면 된다.

<br>

### 🖥 소스 코드

```py
from sys import stdin
a, b = map(int, stdin.readline().split())
print(a - b)
```

<br>

### 💾 느낀점

덧셈과 달리 `sum` 으로 묶을 수 없어서 두 수를 따로 받게 됐다.
연산의 성질이 코드의 모양을 정한다는 점이, 가장 단순한 문제에서도 드러났다.
