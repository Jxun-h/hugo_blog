---
author: ["Jxun-h"]
title: "[BOJ] 4892 숫자 맞추기 게임 with Python"
date: "2026-12-15 18:22:20+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "구현", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/4892" target="_blank">BOJ 4892 숫자 맞추기 게임</a>

<br>

### 💡 조건

1.  친구가 생각한 수 n0에 대해 n1 = 3×n0 이다.

2.  n1이 **짝수면 n2 = n1/2**, 홀수면 **n2 = (n1+1)/2** 이고, n3 = 3×n2, **n4 = n3/9의 몫**이다.

3.  테스트 케이스마다 `번호. odd/even n4` 형식으로 출력한다.

4.  0이 주어지면 입력이 끝난다.

5.  **구현 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
37
38
0
```

#### 실행결과 1

```py
1. odd 18
2. even 19
```

<br>

### ⌨️ 문제 풀이

1.  문제에 적힌 순서를 그대로 따라가면 된다. 판단할 것은 **n1의 홀짝** 하나다.

    ```py
    n1 = n0 * 3
    if n1 % 2 == 0:
        n2 = n1 / 2
    else:
        n2 = (n1 + 1) / 2
    ```

2.  n4는 n3을 9로 나눈 **몫**이므로 정수 나눗셈을 썼다.

    ```py
    print(int(3 * n2 // 9))
    ```

3.  출력이 `1. odd 18` 처럼 한 줄에 이어지므로, 앞부분을 `end=' '` 로 찍고 n4를 이어 붙였다.

4.  테스트 케이스 번호는 1부터 세어 출력할 때마다 하나씩 올린다.

5.  n2를 `/` 로 나누면 실수가 되지만, 마지막에 몫을 구하고 `int` 로 바꿔 출력하므로 결과는 정수다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

case = 1
while 1:
    n0 = int(stdin.readline().rstrip())

    if n0 == 0:
        break

    else:
        n1 = n0 * 3

        if n1 % 2 == 0:
            print('{}. even'.format(case), end=' ')
            case += 1
            n2 = n1 / 2
        else:
            print('{}. odd'.format(case), end=' ')
            case += 1
            n2 = (n1 + 1) / 2

        print(int(3 * n2 // 9))
```

<br>

### 💾 느낀점

문제 설명이 절차로 적혀 있어서 그대로 옮기면 되는 유형이었다.
홀수일 때 1을 더해 나누는 부분이 결국 올림이라는 것을 알고 나면 과정이 더 잘 보인다.
