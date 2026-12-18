---
author: ["Jxun-h"]
title: "[BOJ] 23037 5의 수난 with Python"
date: "2026-12-18 09:58:25+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "수학", "구현", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/23037" target="_blank">BOJ 23037 5의 수난</a>

<br>

### 💡 조건

1.  다섯 자리 양의 정수 **n** (10⁴ ≤ n < 10⁵)이 주어진다.

2.  **각 자릿수의 다섯제곱의 합**을 출력한다.

3.  **수학, 구현 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
12345
```

#### 실행결과 1

```py
4425
```

#### 예제 2

```py
54748
```

#### 실행결과 2

```py
54748
```

#### 예제 3

```py
92727
```

#### 실행결과 3

```py
92727
```

#### 예제 4

```py
93084
```

#### 실행결과 4

```py
93084
```

<br>

### ⌨️ 문제 풀이

1.  입력 문자열을 `rstrip()` 으로 개행을 제거한 뒤 `list(...)` 로 한 글자씩 나눈다.

2.  각 문자를 `int` 로 변환한 뒤 리스트 컴프리헨션으로 `x ** 5` 를 구하고 `sum` 으로 합쳐 출력한다.

    ```py
    print(sum([x ** 5 for x in list(map(int, list(stdin.readline().rstrip())))]))
    ```

<br>

### 🖥 소스 코드

```py
from sys import stdin
print(sum([x ** 5 for x in list(map(int, list(stdin.readline().rstrip())))]))
```

<br>

### 💾 느낀점

숫자를 정수로 받아 나눗셈으로 자릿수를 떼어 내는 대신 문자열로 읽어 바로 분리하니 한 줄로 끝났다.
`stdin.readline()` 끝에 붙는 개행 문자를 `rstrip()` 으로 지우는 것만 주의하면 된다.
