---
author: ["Jxun-h"]
title: "[BOJ] 6778 Which Alien？ with Python"
date: "2026-12-15 18:40:35+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "구현", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/6778" target="_blank">BOJ 6778 Which Alien?</a>

<br>

### 💡 조건

1.  외계인의 **더듬이 수와 눈 수**가 주어진다.

2.  조건에 맞는 종족을 모두 출력한다.
    **TroyMartian**(더듬이 3 이상, 눈 4 이하), **VladSaturnian**(더듬이 6 이하, 눈 2 이상),
    **GraemeMercurian**(더듬이 2 이하, 눈 3 이하) 이다.

3.  맞는 종족이 없으면 아무것도 출력하지 않는다.

4.  **구현 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
4
5
```

#### 실행결과 1

```py
VladSaturnian
```

#### 예제 2

```py
2
3
```

#### 실행결과 2

```py
VladSaturnian
GraemeMercurian
```

#### 예제 3

```py
8
6
```

#### 실행결과 3

```py

```

<br>

### ⌨️ 문제 풀이

1.  종족마다 조건이 **독립적**이고 여러 종족이 동시에 맞을 수 있다.
    그래서 `elif` 가 아니라 **`if` 를 세 번** 따로 썼다.

    ```py
    if 3 <= antenna and eyes <= 4:
        print('TroyMartian')

    if antenna <= 6 and 2 <= eyes:
        print('VladSaturnian')
    ```

2.  `elif` 로 묶으면 먼저 맞는 하나만 출력되어 틀린다.

3.  출력 순서는 문제에 적힌 종족 순서와 같게 두었다.

4.  아무 조건도 맞지 않으면 출력이 없다. 따로 처리할 것이 없다.

<br>

### 🖥 소스 코드

```py
from sys import stdin
antenna = int(stdin.readline().rstrip())
eyes = int(stdin.readline().rstrip())

if 3 <= antenna and eyes <= 4:
    print('TroyMartian')

if antenna <= 6 and 2 <= eyes:
    print('VladSaturnian')

if antenna <= 2 and eyes <= 3:
    print('GraemeMercurian')
```

<br>

### 💾 느낀점

조건이 배타적인지 아닌지에 따라 `if` 와 `elif` 가 갈린다는 걸 분명히 보여 주는 문제였다.
답이 여러 개일 수 있다는 문장을 먼저 읽어 두지 않으면 습관적으로 `elif` 를 쓰게 된다.
