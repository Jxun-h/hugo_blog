---
author: ["Jxun-h"]
title: "[BOJ] 15873 공백 없는 A+B with Python"
date: "2026-12-15 19:42:10+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "수학", "문자열", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/15873" target="_blank">BOJ 15873 공백 없는 A+B</a>

<br>

### 💡 조건

1.  자연수 A, B(0 < A, B ≤ 10)가 **공백 없이 붙어서** 한 줄로 주어진다.

2.  A+B를 출력한다.

3.  앞에 불필요한 0은 붙지 않는다.

4.  **수학, 문자열 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
37
```

#### 실행결과 1

```py
10
```

#### 예제 2

```py
102
```

#### 실행결과 2

```py
12
```

<br>

### ⌨️ 문제 풀이

1.  두 수가 붙어 있으므로 **어디서 끊을지**를 정해야 한다.
    두 수 모두 10 이하라 길이로 경우가 갈린다.

2.  **길이가 2면** 한 자리씩이다. 그대로 끊는다.

3.  **길이가 4면** 둘 다 10이므로 `10 + 10` 이다.

4.  **길이가 3이면** 한쪽이 10이다. 앞 두 글자가 `10` 이면 앞이 10이고,
    그렇지 않으면 뒤 두 글자가 10이다.

    ```py
    if int(num[0]+num[1]) > 10:
        print(eval(num[0] + '+' + num[1] + num[-1]))
    else:
        print(eval(num[0] + num[1] + '+' + num[-1]))
    ```

5.  0이 앞에 붙지 않는다는 조건 덕분에 `0`으로 시작하는 애매한 경우가 없다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

num = list(stdin.readline().rstrip())
if len(num) == 3:
    if int(num[0]+num[1]) > 10:
        print(eval(num[0] + '+' + num[1] + num[-1]))
    else:
        print(eval(num[0] + num[1] + '+' + num[-1]))
elif len(num) == 4:
    print(eval(num[0] + num[1] + '+' + num[-2] + num[-1]))
else:
    print(eval(num[0] + '+' + num[1]))
```

<br>

### 💾 느낀점

A와 B가 10 이하라는 조건이 곧 "문자열 길이가 2, 3, 4뿐"이라는 뜻이어서 경우가 세 가지로 줄었다.
길이가 3일 때 어느 쪽이 10인지 가르는 부분이 유일하게 생각할 거리였다.
