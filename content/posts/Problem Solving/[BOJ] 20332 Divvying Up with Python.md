---
author: ["Jxun-h"]
title: "[BOJ] 20332 Divvying Up with Python"
date: "2026-12-16 08:55:25+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "수학", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/20332" target="_blank">BOJ 20332 Divvying Up</a>

<br>

### 💡 조건

1.  여러 대회의 상금이 주어진다.

2.  **세 명이 똑같이 나눠 가질 수 있는지** 판정한다.

3.  가능하면 `yes`, 아니면 `no` 를 출력한다.

4.  **수학 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
2
10 3
```

#### 실행결과 1

```py
no
```

#### 예제 2

```py
3
9 8 7
```

#### 실행결과 2

```py
yes
```

<br>

### ⌨️ 문제 풀이

1.  대회마다 금액을 자유롭게 나눠 줄 수 있으므로, **전체 합만** 보면 된다.

2.  세 명이 똑같이 가지려면 합이 **3으로 나누어떨어져야** 한다.

    ```py
    print('yes' if w % 3 == 0 else 'no')
    ```

3.  각 대회의 금액을 어떻게 쪼갤지는 생각할 필요가 없다.
    금액을 원하는 대로 나눌 수 있기 때문이다.

4.  대회 수는 읽기만 하고 쓰지 않는다.

5.  조건을 잘못 읽으면 대회마다 3으로 나누려 해서 틀린다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

n, w = int(stdin.readline()), sum(list(map(int, stdin.readline().split())))
print('yes' if w % 3 == 0 else 'no')
```

<br>

### 💾 느낀점

문제 설명이 길지만 "금액을 마음대로 나눌 수 있다"는 한 줄이 모든 것을 정리해 준다.
합의 나머지만 보면 된다는 결론에 이르면 코드가 두 줄로 끝난다.
