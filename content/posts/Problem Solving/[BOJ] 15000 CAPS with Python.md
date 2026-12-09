---
author: ["Jxun-h"]
title: "[BOJ] 15000 CAPS with Python"
date: "2026-12-09 10:38:00+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "문자열", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/15000" target="_blank">BOJ 15000 CAPS</a>

<br>

### 💡 조건

1.  소문자로만 이루어진 문자열이 한 줄 주어진다.

2.  모든 글자를 **대문자로 바꿔** 출력한다.

3.  문자열의 길이는 최대 **10의 6제곱**이다.

4.  **문자열 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
alert
```

#### 실행결과 1

```py
ALERT
```

#### 예제 2

```py
earthisunderattack
```

#### 실행결과 2

```py
EARTHISUNDERATTACK
```

#### 예제 3

```py
canyoupickupsomegroceries
```

#### 실행결과 3

```py
CANYOUPICKUPSOMEGROCERIES
```

<br>

### ⌨️ 문제 풀이

1.  바꾸는 규칙이 하나뿐이라 `upper()` 한 번이면 된다.

    ```py
    print(s.upper())
    ```

2.  길이가 100만까지라 **글자 하나씩 돌면서 바꾸면 느리다.**
    `upper()` 는 내부에서 한 번에 처리하므로 그럴 걱정이 없다.

3.  입력도 `input()` 보다 `stdin.readline()` 이 빠르다.
    길이가 큰 문제에서는 입력 방법부터 정해 두는 편이 안전하다.

4.  `rstrip()` 으로 개행을 떼지 않으면 출력에 빈 줄이 하나 더 붙는다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

s = stdin.readline().rstrip()

print(s.upper())
```

<br>

### 💾 느낀점

할 일은 한 줄이지만 길이가 100만이라는 조건이 붙어 있어서, 입력을 어떻게 받을지부터 생각하게 됐다.
문자열 전체를 한 번에 다루는 함수가 있을 때는 직접 돌지 않는 것이 거의 항상 낫다.
