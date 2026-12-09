---
author: ["Jxun-h"]
title: "[BOJ] 1013 Contact with Python"
date: "2026-12-09 09:04:00+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "문자열", "정규 표현식", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/1013" target="_blank">BOJ 1013 Contact</a>

<br>

### 💡 조건

1.  전파는 0과 1로만 이루어진 문자열이다. `x+` 는 x의 1회 이상 반복, `|` 는 **또는**을 뜻한다.

2.  주어진 전파가 **`(100+1+ | 01)+`** 패턴에 맞으면 `YES`, 아니면 `NO` 를 출력한다.

3.  테스트 케이스마다 문자열이 주어지고 길이는 200 이하이다.

4.  **문자열, 정규 표현식 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
3
10010111
011000100110001
0110001011001
```

#### 실행결과 1

```py
NO
NO
YES
```

<br>

### ⌨️ 문제 풀이

1.  문제가 쓴 패턴 표기가 **정규식과 거의 그대로 같다.**
    `+` 도 `|` 도 정규식에서 같은 뜻이므로 옮겨 적기만 하면 된다.

    ```py
    patterns = '(100+1+|01)+'
    res = re.fullmatch(patterns, s)
    ```

2.  여기서 중요한 것은 **`fullmatch`** 다.
    `match` 는 **앞부분만** 맞아도 성공하므로 뒤에 쓰레기가 붙은 문자열을 걸러내지 못한다.

3.  직접 풀려면 앞에서부터 `01` 또는 `100+1+` 로 끊어 보는 DP가 된다.
    `ok[i]` 를 "앞 i글자를 패턴으로 쪼갤 수 있는가"로 두고 채워 가면 된다.

4.  길이가 200 이하라 어느 쪽이든 시간은 넉넉하다.
    다만 문제 표기를 그대로 옮길 수 있다면 그게 가장 틀릴 여지가 적다.

<br>

### 🖥 소스 코드

```py
import re
from sys import stdin

for _ in range(int(stdin.readline())):
    s = stdin.readline().rstrip()
    patterns = '(100+1+|01)+'
    res = re.fullmatch(patterns, s)
    print('YES' if res is not None else 'NO')
```

<br>

### 💾 느낀점

정규식을 알고 있으면 지문을 그대로 베끼는 문제, 모르면 DP를 짜야 하는 문제였다.
`match` 와 `fullmatch` 의 차이를 확실히 짚고 넘어가게 됐다.
