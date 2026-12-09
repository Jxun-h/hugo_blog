---
author: ["Jxun-h"]
title: "[BOJ] 2744 대소문자 바꾸기 with Python"
date: "2026-12-09 10:02:00+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "문자열", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/2744" target="_blank">BOJ 2744 대소문자 바꾸기</a>

<br>

### 💡 조건

1.  영어 소문자와 대문자로 이루어진 단어를 입력받는다.

2.  **대문자는 소문자로, 소문자는 대문자로** 바꿔 출력한다.

3.  단어의 길이는 최대 100이다.

4.  **문자열 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
WrongAnswer
```

#### 실행결과 1

```py
wRONGaNSWER
```

<br>

### ⌨️ 문제 풀이

1.  글자를 하나씩 보면서 대문자인지 판별하고 반대로 뒤집으면 된다.

2.  대문자 판별은 `isupper()`, 바꾸는 것은 `lower()` 와 `upper()` 를 쓴다.

    ```py
    if i.isupper():
        answer += i.lower()
    else:
        answer += i.upper()
    ```

3.  입력이 소문자와 대문자로만 이루어져 있다고 했으므로 `else` 는 곧 소문자다.
    숫자나 기호가 섞여 있었다면 `islower()` 로 한 번 더 걸러야 했을 것이다.

4.  결과는 `answer` 에 이어 붙였다가 마지막에 한 번만 출력한다.

<br>

### 🖥 소스 코드

```py
from sys import stdin
s = stdin.readline().rstrip()
answer = ''
for i in s:
    if i.isupper():
        answer += i.lower()
    else:
        answer += i.upper()
print(answer)
```

<br>

### 💾 느낀점

`swapcase()` 라는 함수가 있다는 걸 나중에 알았지만, 한 글자씩 보며 뒤집는 쪽이 조건을 눈으로 확인하기에는 더 나았다.
