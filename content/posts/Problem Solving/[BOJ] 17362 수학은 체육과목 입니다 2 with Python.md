---
author: ["Jxun-h"]
title: "[BOJ] 17362 수학은 체육과목 입니다 2 with Python"
date: "2026-12-15 19:58:30+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "수학", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/17362" target="_blank">BOJ 17362 수학은 체육과목 입니다 2</a>

<br>

### 💡 조건

1.  어떤 수열의 n번째 항이 1부터 5 중 무엇인지 맞히는 문제다.

2.  n은 10억 이하의 자연수다.

3.  답에 해당하는 번호(1~5)를 출력한다.

4.  **수학 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
3
```

#### 실행결과 1

```py
3
```

#### 예제 2

```py
1000
```

#### 실행결과 2

```py
2
```

<br>

### ⌨️ 문제 풀이

1.  작은 n부터 답을 적어 보면 **8을 주기로 같은 모양이 반복**된다.

2.  그래서 n을 8로 나눈 나머지만 보면 된다.

    ```py
    n = int(...) % 8
    if n == 1:
        print(1)
    elif n in [2, 0]:
        print(2)
    ```

3.  나머지가 0인 경우는 8의 배수이므로 8과 같은 자리로 묶인다.

4.  주기가 대칭이라 **3과 7, 4와 6이 같은 답**을 갖는다.
    가운데인 5가 따로 남는다.

5.  n이 10억이어도 나머지 연산 한 번이면 끝난다.

6.  주기를 찾는 과정은 작은 n을 직접 계산해 표로 적어 보는 것이 가장 빠르다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

n = int(stdin.readline().rstrip()) % 8

if n == 1:
    print(1)
elif n in [2, 0]:
    print(2)
elif n in [3, 7]:
    print(3)
elif n in [4, 6]:
    print(4)
else:
    print(5)
```

<br>

### 💾 느낀점

규칙을 찾는 문제라, 답을 표로 적어 놓고 반복되는 지점을 찾는 것이 풀이의 전부였다.
주기가 8이고 가운데를 기준으로 대칭이라는 것까지 보이면 조건문이 다섯 줄로 정리된다.
