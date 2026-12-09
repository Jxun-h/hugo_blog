---
author: ["Jxun-h"]
title: "[BOJ] 31403 $A + B - C$ with Python"
date: "2026-12-09 10:47:30+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "문자열", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/31403" target="_blank">BOJ 31403 $A + B - C$</a>

<br>

### 💡 조건

1.  정수 A, B, C가 한 줄에 하나씩 주어진다.

2.  첫 줄에는 셋을 **수로 보고** 계산한 `A+B-C` 를 출력한다.

3.  둘째 줄에는 셋을 **문자열로 보고** 계산한 `A+B-C` 를 출력한다.
    문자열에서 `+` 는 이어 붙이기, `-` 는 수로 해석한 뒤의 뺄셈이다.

4.  모든 수는 1 이상 1,000 이하이고 0으로 시작하지 않는다.

5.  **문자열 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
3
4
5
```

#### 실행결과 1

```py
2
29
```

<br>

### ⌨️ 문제 풀이

1.  같은 입력을 **두 가지로 해석**해야 하므로, 일단 문자열로 받아 둔다.
    수가 필요할 때만 `int` 로 바꾼다.

2.  첫 줄은 평범한 덧셈과 뺄셈이다.

    ```py
    print(int(a) + int(b) - int(c))
    ```

3.  둘째 줄은 A와 B를 **문자열 그대로 이어 붙인 뒤** 수로 바꿔 C를 뺀다.

    ```py
    print(int(a+b) - int(c))
    ```

4.  `a+b` 가 문자열끼리의 덧셈이라 `12` 와 `34` 가 `1234` 가 된다.
    같은 `+` 기호가 형에 따라 다르게 동작하는 점이 문제의 핵심이다.

5.  `int()` 는 앞뒤 공백과 개행을 무시하므로 중간 값에 개행이 섞여 있어도 결과가 달라지지 않는다.

<br>

### 🖥 소스 코드

```py
from sys import stdin as st

a, b, c = st.readline().rstrip(), st.readline(), st.readline().rstrip()

print(int(a) + int(b) - int(c))
print(int(a+b) - int(c))
```

<br>

### 💾 느낀점

JavaScript에서 자주 겪는 형 변환 문제를 파이썬으로 옮겨 놓은 문제였다.
`+` 가 수와 문자열에서 다르게 동작한다는 점을 두 줄의 출력으로 나란히 보여 줘서, 설명 없이도 차이가 눈에 들어왔다.
