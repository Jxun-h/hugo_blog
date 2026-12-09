---
author: ["Jxun-h"]
title: "[BOJ] 1330 두 수 비교하기 with Python"
date: "2026-12-09 17:17:20+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "구현", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/1330" target="_blank">BOJ 1330 두 수 비교하기</a>

<br>

### 💡 조건

1.  두 정수 A와 B가 주어진다. (-10,000 ≤ A, B ≤ 10,000)

2.  A가 B보다 크면 `>`, 작으면 `<`, 같으면 `==` 를 출력한다.

3.  **구현 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
1 2
```

#### 실행결과 1

```py
<
```

#### 예제 2

```py
10 2
```

#### 실행결과 2

```py
>
```

#### 예제 3

```py
5 5
```

#### 실행결과 3

```py
==
```

<br>

### ⌨️ 문제 풀이

1.  조건문 세 갈래로 끝나는 문제다.

    ```py
    if a > b:
        print('>')
    elif a < b:
        print('<')
    else:
        print('==')
    ```

2.  앞의 두 조건이 모두 아니면 같다는 뜻이므로 마지막은 `else` 로 두면 된다.

3.  출력이 기호 문자열이라 따옴표 안에 그대로 적는다. `==` 는 두 글자인 점만 주의한다.

<br>

### 🖥 소스 코드

```py
from sys import stdin
a, b = map(int, stdin.readline().split())

if a > b:
    print('>')
elif a < b:
    print('<')
else:
    print('==')
```

<br>

### 💾 느낀점

조건문의 기본형을 묻는 문제였다. 마지막 경우를 `elif a == b` 로 적어도 되지만, `else` 가 더 간결하다고 생각한다.
