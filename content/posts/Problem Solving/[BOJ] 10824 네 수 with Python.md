---
author: ["Jxun-h"]
title: "[BOJ] 10824 네 수 with Python"
date: "2026-12-09 10:28:20+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "문자열", "수학", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/10824" target="_blank">BOJ 10824 네 수</a>

<br>

### 💡 조건

1.  네 자연수 A, B, C, D가 주어진다.

2.  **A 뒤에 B를 붙인 수**와 **C 뒤에 D를 붙인 수**의 합을 구한다.
    20과 30을 붙이면 2030이다.

3.  각 수는 1 이상 1,000,000 이하다.

4.  **문자열, 수학 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
10 20 30 40
```

#### 실행결과 1

```py
4060
```

<br>

### ⌨️ 문제 풀이

1.  "뒤에 붙인다"는 것은 수의 연산이 아니라 **문자열 이어 붙이기**다.
    그래서 입력을 정수가 아니라 문자열로 받는다.

    ```py
    a, b, c, d = map(str, stdin.readline().rstrip().split())
    ```

2.  `a + b` 는 두 문자열을 이어 붙여 `2030` 같은 문자열을 만든다.

3.  이어 붙인 두 문자열 사이에 `+` 를 끼워 넣으면 덧셈 수식이 된다.
    그대로 `eval` 에 넘겨 계산한다.

    ```py
    print(eval((a + b)+'+'+(c + d)))
    ```

4.  `int()` 로 바꿔 더해도 결과는 같지만, 붙이는 과정과 더하는 과정을 한 식에 담을 수 있었다.

5.  각 수가 백만 이하라 붙여도 최대 열세 자리 정도이고, 파이썬 정수라 자릿수 걱정이 없다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

a, b, c, d = map(str, stdin.readline().rstrip().split())

print(eval((a + b)+'+'+(c + d)))
```

<br>

### 💾 느낀점

붙이기는 문자열, 더하기는 수라는 점이 섞여 있어서 어느 쪽으로 받을지만 정하면 끝나는 문제였다.
`int` 로 바꾸는 대신 수식을 만들어 넘기는 방식이 "붙인 다음 더한다"는 순서를 그대로 보여 줬다.
