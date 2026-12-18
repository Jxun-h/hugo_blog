---
author: ["Jxun-h"]
title: "[BOJ] 24883 자동완성 with Python"
date: "2026-12-18 10:48:10+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "구현", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/24883" target="_blank">BOJ 24883 자동완성</a>

<br>

### 💡 조건

1.  알파벳 문자 하나가 주어진다.

2.  주어진 문자가 `N` 또는 `n` 이면 `Naver D2`, 아니면 `Naver Whale` 을 출력한다.

3.  **구현 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
N
```

#### 실행결과 1

```py
Naver D2
```

#### 예제 2

```py
n
```

#### 실행결과 2

```py
Naver D2
```

#### 예제 3

```py
A
```

#### 실행결과 3

```py
Naver Whale
```

#### 예제 4

```py
g
```

#### 실행결과 4

```py
Naver Whale
```

<br>

### ⌨️ 문제 풀이

1.  한 줄을 입력받아 `rstrip()` 으로 개행을 제거한 문자 `s` 를 얻는다.

2.  `s == 'n' or s == 'N'` 이면 `'Naver D2'`, 그렇지 않으면 `'Naver Whale'` 을 출력한다.

    ```py
    if s == 'n' or s == 'N':
        print('Naver D2')
    else:
        print('Naver Whale')
    ```

<br>

### 🖥 소스 코드

```py
from sys import stdin
s = stdin.readline().rstrip()
if s == 'n' or s == 'N':
    print('Naver D2')
else:
    print('Naver Whale')
```

<br>

### 💾 느낀점

대소문자 `N` 과 `n` 두 경우를 묶어 분기하면 끝나는 단순 조건문 문제였다.
출력 문자열의 띄어쓰기와 대소문자만 지문 그대로 맞췄다.
