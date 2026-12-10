---
author: ["Jxun-h"]
title: "[BOJ] 15917 노솔브 방지문제야!! with Python"
date: "2026-12-10 09:35:00+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "구현", "비트마스킹", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/15917" target="_blank">BOJ 15917 노솔브 방지문제야!!</a>

<br>

### 💡 조건

1.  쿼리의 수 Q가 주어진다. (1 ≤ Q ≤ 10<sup>6</sup>)

2.  각 줄에 자연수 a가 주어진다. (1 ≤ a ≤ 2<sup>31</sup>-1)

3.  a를 **2의 거듭제곱 꼴로 나타낼 수 있으면 1**, 아니면 0을 출력한다.

4.  **구현, 비트마스킹 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
10
1
2
7
4
14
32
33
34
35
36
```

#### 실행결과 1

```py
1
1
0
1
0
1
0
0
0
0
```

<br>

### ⌨️ 문제 풀이

1.  2의 거듭제곱은 이진수로 적으면 **1이 하나뿐**이다. 그래서 이진수 표현을 보고 판단했다.

2.  `bin(n)` 은 `0b` 로 시작하므로 앞의 세 글자를 잘라내면 **맨 앞의 1을 뺀 나머지 비트**가 남는다.

    ```py
    if '1' in bin(n)[3:]:
        print(0)
    else:
        print(1)
    ```

3.  남은 자리에 1이 하나라도 있으면 2의 거듭제곱이 아니다.

4.  홀수는 1을 빼면 모두 거듭제곱이 될 수 없으므로 먼저 걸러 냈다. 1만 예외로 통과시킨다.

5.  `n & (n-1) == 0` 으로 판정하는 방법이 더 짧지만, 이진수 문자열을 보는 쪽이 눈으로 따라가기 쉬웠다.

6.  쿼리가 100만 개까지라 입력은 `stdin.readline` 으로 받았다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

q = int(stdin.readline().rstrip())

for step in range(q):
    n = int(stdin.readline().rstrip())
    if n == 1 or n % 2 == 0:
        if '1' in bin(n)[3:]:
            print(0)
        else:
            print(1)
    else:
        print(0)
```

<br>

### 💾 느낀점

2의 거듭제곱 판정은 비트로 보면 "1이 하나"라는 한 문장으로 끝나는 문제였다.
비트 연산으로 접는 방법도 있지만, 이진수 문자열을 직접 들여다보는 쪽이 처음 풀 때는 더 분명했다.
