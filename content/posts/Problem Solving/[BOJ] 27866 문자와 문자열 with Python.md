---
author: ["Jxun-h"]
title: "[BOJ] 27866 문자와 문자열 with Python"
date: "2026-12-09 10:47:25+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "문자열", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/27866" target="_blank">BOJ 27866 문자와 문자열</a>

<br>

### 💡 조건

1.  단어 S와 정수 i가 주어진다.

2.  S의 **i번째 글자**를 출력한다.

3.  단어의 길이는 최대 1,000이고 1 ≤ i ≤ |S| 다.

4.  **문자열 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
Sprout
3
```

#### 실행결과 1

```py
r
```

#### 예제 2

```py
shiftpsh
6
```

#### 실행결과 2

```py
p
```

#### 예제 3

```py
Baekjoon
4
```

#### 실행결과 3

```py
k
```

<br>

### ⌨️ 문제 풀이

1.  문제에서 말하는 "i번째"는 **1부터 세는 번호**다.
    파이썬 인덱스는 0부터 시작하므로 1을 빼야 한다.

    ```py
    print(s[i-1])
    ```

2.  이 한 칸 차이를 빠뜨리면 바로 옆 글자가 나온다.

3.  i가 1 이상 길이 이하임이 보장돼 있어 범위를 확인할 필요가 없다.

4.  두 줄을 각각 읽고 두 번째 줄만 `int` 로 바꾼다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

s = stdin.readline().rstrip()
i = int(stdin.readline())
print(s[i-1])
```

<br>

### 💾 느낀점

인덱스가 0부터인지 1부터인지만 맞추면 끝나는 문제였다.
짧은 문제일수록 이런 한 칸 차이가 전부라서, 오히려 한 번 더 확인하게 된다.
