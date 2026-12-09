---
author: ["Jxun-h"]
title: "[BOJ] 10869 사칙연산 with Python"
date: "2026-12-09 11:17:05+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "구현", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/10869" target="_blank">BOJ 10869 사칙연산</a>

<br>

### 💡 조건

1.  두 자연수 A와 B가 주어진다.

2.  `A+B`, `A-B`, `A*B`, **`A/B`(몫)**, `A%B`(나머지)를 차례로 출력한다.

3.  1 ≤ A, B ≤ 10,000 이다.

4.  **구현 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
7 3
```

#### 실행결과 1

```py
10
4
21
2
1
```

<br>

### ⌨️ 문제 풀이

1.  다섯 값을 **리스트에 담아 두었다가** 순서대로 출력한다.
    `print` 를 다섯 번 쓰는 것과 같지만 식이 한눈에 보인다.

    ```py
    ans = [a + b, a - b, a * b, a // b, a % b]
    ```

2.  나눗셈은 **몫**을 요구하므로 `/` 가 아니라 `//` 를 써야 한다.
    `/` 는 실수를 돌려주므로 `2.0` 같은 모양이 나와 틀린다.

3.  `%` 는 나머지를 돌려준다. 두 수가 자연수라 부호를 신경 쓸 일은 없다.

4.  리스트를 돌며 한 줄씩 출력한다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

a, b = map(int, stdin.readline().split())
ans = [a + b, a - b, a * b, a // b, a % b]
for i in ans:
    print(i)
```

<br>

### 💾 느낀점

연산자 다섯 개를 쓰는 문제지만, 실제로 걸리는 곳은 **몫을 구하는 연산자**뿐이다.
`/` 와 `//` 의 차이를 모르면 통과하지 못하도록 만든 문제라고 느꼈다.
