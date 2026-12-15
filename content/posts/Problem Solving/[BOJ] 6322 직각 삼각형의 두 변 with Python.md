---
author: ["Jxun-h"]
title: "[BOJ] 6322 직각 삼각형의 두 변 with Python"
date: "2026-12-15 20:54:00+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "수학", "기하학", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/6322" target="_blank">BOJ 6322 직각 삼각형의 두 변</a>

<br>

### 💡 조건

1.  직각삼각형의 세 변 a, b, c(**c가 빗변**) 중 하나가 **-1**로 주어진다.

2.  나머지 두 변으로 **모르는 변의 길이**를 소수점 셋째 자리까지 구한다.

3.  삼각형을 만들 수 없으면 `Impossible.` 을 출력한다.

4.  `0 0 0` 이 나오면 끝나고, 테스트 케이스마다 번호와 빈 줄을 출력한다.

5.  **수학, 기하 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
3 4 -1
-1 2 7
5 -1 3
0 0 0
```

#### 실행결과 1

```py
Triangle #1
c = 5.000

Triangle #2
a = 6.708

Triangle #3
Impossible.
```

<br>

### ⌨️ 문제 풀이

1.  **어느 변이 -1인지** 먼저 찾는다. 리스트의 `index` 로 위치를 알 수 있다.

2.  빗변 c를 모르면 `√(a² + b²)` 이고, 다른 변을 모르면 `√(c² - 다른 변²)` 이다.

    ```py
    if d[arr.index(-1)] == 'c':
        c = ((a ** 2) + (b ** 2)) ** 0.5
    ```

3.  빗변이 아닌 변을 구할 때는 **제곱이 음수가 될 수 있다.**
    그 경우 삼각형이 만들어지지 않으므로 `Impossible.` 을 출력한다.

    ```py
    if b > 0:
        print('b = %.3f' % b ** 0.5)
    else:
        print('Impossible.')
    ```

4.  제곱근을 씌우기 **전에** 부호를 확인해야 오류가 나지 않는다.

5.  출력 형식에 테스트 케이스 번호와 빈 줄이 들어가므로 그 순서를 맞춘다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

d = {0: 'a', 1: 'b', 2: 'c'}
t_c = 1
while 1:

    arr = list(map(int, stdin.readline().rstrip().split()))
    a, b, c = arr

    if arr[0] == arr[1] == arr[2] == 0:
        break

    else:
        if d[arr.index(-1)] == 'c':
            c = ((a ** 2) + (b ** 2)) ** 0.5
            print('Triangle #{}'.format(t_c))
            print('c = %.3f' % c)
            t_c += 1

        elif d[arr.index(-1)] == 'b':
            b = ((c ** 2) - (a ** 2))
            print('Triangle #{}'.format(t_c))
            if b > 0:
                print('b = %.3f' % b ** 0.5)
            else:
                print('Impossible.')
            t_c += 1

        else:
            a = ((c ** 2) - (b ** 2))
            print('Triangle #{}'.format(t_c))
            if a > 0:
                print('a = %.3f' % a ** 0.5)

            else:
                print('Impossible.')
            t_c += 1

    print()
```

<br>

### 💾 느낀점

피타고라스 식 자체는 간단한데, 어느 변이 빠졌는지에 따라 식이 달라져 분기가 생긴다.
제곱근을 씌우기 전에 음수인지 확인하는 순서를 지키는 것이 이 문제에서 가장 중요한 부분이었다.
