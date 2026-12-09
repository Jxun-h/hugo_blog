---
author: ["Jxun-h"]
title: "[BOJ] 11654 아스키 코드 with Python"
date: "2026-12-09 17:05:35+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "구현", "문자열", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/11654" target="_blank">BOJ 11654 아스키 코드</a>

<br>

### 💡 조건

1.  알파벳 소문자, 대문자, 숫자 0-9 중 **하나**가 주어진다.

2.  주어진 글자의 **아스키 코드값**을 출력한다.

3.  **구현, 문자열 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
A
```

#### 실행결과 1

```py
65
```

#### 예제 2

```py
C
```

#### 실행결과 2

```py
67
```

#### 예제 3

```py
0
```

#### 실행결과 3

```py
48
```

#### 예제 4

```py
9
```

#### 실행결과 4

```py
57
```

<br>

### ⌨️ 문제 풀이

1.  글자를 코드값으로 바꾸는 내장 함수 `ord` 를 쓰면 한 줄로 끝난다.

    ```py
    print(ord(stdin.readline().rstrip()))
    ```

2.  `stdin.readline()` 은 줄 끝의 개행까지 가져오므로 `rstrip()` 으로 떼어 낸다.
    떼지 않으면 두 글자가 되어 `ord` 가 예외를 낸다.

3.  반대로 코드값을 글자로 바꾸는 함수는 `chr` 이다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

print(ord(stdin.readline().rstrip()))
```

<br>

### 💾 느낀점

`ord` 하나를 아는지 묻는 문제였지만, 개행을 떼지 않으면 바로 터진다는 점에서 입력 처리 연습도 되는 문제였다.
