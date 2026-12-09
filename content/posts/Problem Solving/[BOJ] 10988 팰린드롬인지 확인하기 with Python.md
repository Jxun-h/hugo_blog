---
author: ["Jxun-h"]
title: "[BOJ] 10988 팰린드롬인지 확인하기 with Python"
date: "2026-12-09 10:30:10+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "문자열", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/10988" target="_blank">BOJ 10988 팰린드롬인지 확인하기</a>

<br>

### 💡 조건

1.  알파벳 소문자로만 이루어진 단어가 주어진다.

2.  **팰린드롬**이면 1, 아니면 0을 출력한다.

3.  팰린드롬은 앞으로 읽을 때와 거꾸로 읽을 때가 같은 단어다.

4.  단어의 길이는 1 이상 100 이하다.

5.  **문자열 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
level
```

#### 실행결과 1

```py
1
```

#### 예제 2

```py
baekjoon
```

#### 실행결과 2

```py
0
```

<br>

### ⌨️ 문제 풀이

1.  정의 그대로 **거꾸로 뒤집어 비교**하면 된다.

2.  `reversed` 로 거꾸로 꺼낸 뒤 리스트로 만들어 비교한다.
    `reversed` 는 그 자체로는 반복자라서 바로 비교할 수 없기 때문이다.

    ```py
    s = list(stdin.readline().rstrip())
    r = list(reversed(s))
    ```

3.  두 리스트가 같으면 팰린드롬이다.
    리스트는 길이와 각 자리를 한 번에 비교해 주므로 반복문을 따로 쓸 필요가 없다.

4.  가운데를 기준으로 양 끝을 맞대어 보는 방법도 있지만,
    길이가 100 이하라 통째로 뒤집어 비교해도 충분하다.

5.  `rstrip()` 을 빠뜨리면 개행이 끝에 붙어 절대 팰린드롬이 되지 않는다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

s = list(stdin.readline().rstrip())
r = list(reversed(s))
if s == r:
    print(1)
else:
    print(0)
```

<br>

### 💾 느낀점

문제에 적힌 정의를 그대로 코드로 옮길 수 있는 문제였다.
`reversed` 가 바로 비교되지 않아 `list` 로 감싸야 한다는 점만 걸렸는데, 그게 반복자와 리스트의 차이를 떠올리게 했다.
