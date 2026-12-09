---
author: ["Jxun-h"]
title: "[BOJ] 10952 A+B - 5 with Python"
date: "2026-12-09 16:50:05+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "구현", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/10952" target="_blank">BOJ 10952 A+B - 5</a>

<br>

### 💡 조건

1.  입력이 여러 개의 테스트 케이스로 이루어져 있다.

2.  각 줄에 두 정수 A와 B가 주어진다. (0 < A, B < 10)

3.  **입력의 마지막에는 0 두 개**가 들어온다. 그 줄은 처리하지 않는다.

4.  각 테스트 케이스마다 A+B 를 출력한다.

5.  **구현 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
1 1
2 3
3 4
9 8
5 2
0 0
```

#### 실행결과 1

```py
2
5
7
17
7
```

<br>

### ⌨️ 문제 풀이

1.  끝을 알려 주는 줄이 정해져 있으므로 예외를 쓸 필요가 없다.

2.  한 줄을 읽고 **두 값이 모두 0이면 바로 멈춘다.**

    ```py
    while 1:
        n, m = map(int, stdin.readline().split())
        if n == 0 == m:
            break

        print(n + m)
    ```

3.  `n == 0 == m` 은 `n == 0 and 0 == m` 과 같은 연쇄 비교다.

4.  종료 조건을 출력보다 먼저 두었기 때문에 `0 0` 에 대한 답인 0 이 찍히지 않는다.

5.  A와 B가 0보다 크다는 조건 덕분에 `0 0` 을 종료 표시로 삼아도 실제 값과 겹치지 않는다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

while 1:
    n, m = map(int, stdin.readline().split())
    if n == 0 == m:
        break
        
    print(n + m)
```

<br>

### 💾 느낀점

앞 문제와 입력만 다르고 할 일은 같은데, 끝을 알려 주는 줄이 있는 쪽이 코드가 훨씬 단정해졌다.
종료 조건을 출력 앞에 둘지 뒤에 둘지만 틀리지 않으면 되는 문제였다.
