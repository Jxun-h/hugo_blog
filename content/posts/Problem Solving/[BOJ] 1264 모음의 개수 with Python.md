---
author: ["Jxun-h"]
title: "[BOJ] 1264 모음의 개수 with Python"
date: "2026-12-09 09:24:00+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "문자열", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/1264" target="_blank">BOJ 1264 모음의 개수</a>

<br>

### 💡 조건

1.  영문 문장을 입력받아 **모음의 개수**를 센다. 모음은 a, e, i, o, u이며 **대소문자를 모두** 센다.

2.  각 줄은 최대 255글자이고 영어 대소문자와 `,` `.` `!` `?` 공백으로 이루어진다.

3.  입력의 끝에는 `#` 한 글자만 있는 줄이 주어진다.

4.  **문자열 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
How are you today?
Quite well, thank you, how about yourself?
I live at number twenty four.
#
```

#### 실행결과 1

```py
7
14
9
```

<br>

### ⌨️ 문제 풀이

1.  대소문자를 모두 세야 하므로 먼저 `lower()` 로 통일한다. 그러면 소문자 다섯 개만 보면 된다.

2.  모음마다 `count` 를 불러 더한다. 다섯 번이면 끝난다.

    ```py
    for s in ['a', 'e', 'i', 'o', 'u']:
        res += string.count(s)
    ```

3.  입력은 `#` 을 만날 때까지 계속 읽는다.
    개수가 주어지지 않는 형식이라 `while 1` + `break` 가 자연스럽다.

4.  한 줄씩 바로 출력하므로 결과를 모아 둘 필요가 없다.

<br>

### 🖥 소스 코드

```py
from sys import stdin



while 1:
    string = stdin.readline().rstrip().lower()
    if string == '#':
        break
    res = 0

    for s in ['a', 'e', 'i', 'o', 'u']:
        res += string.count(s)
    print(res)
```

<br>

### 💾 느낀점

`count` 를 다섯 번 부르는 것이 한 글자씩 훑는 것보다 짧고 읽기도 좋았다.
입력이 `#` 으로 끝나는 형식은 종료 조건을 먼저 적어 두면 헷갈리지 않는다.
