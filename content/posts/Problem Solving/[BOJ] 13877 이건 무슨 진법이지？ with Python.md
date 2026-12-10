---
author: ["Jxun-h"]
title: "[BOJ] 13877 이건 무슨 진법이지？ with Python"
date: "2026-12-10 09:00:05+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "구현", "수학", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/13877" target="_blank">BOJ 13877 이건 무슨 진법이지?</a>

<br>

### 💡 조건

1.  테스트 케이스마다 **번호 K**와 10진수로 표현된 문자열이 주어진다. (1 ≤ T ≤ 10000, 문자열 길이 ≤ 7)

2.  그 문자열을 **8진수, 10진수, 16진수**로 각각 해석한 값을 구한다.

3.  번호 K와 세 값을 공백으로 구분해 출력한다.

4.  **8진수로 해석할 수 없으면** 그 자리에 0을 출력한다.

5.  **구현, 수학 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
4
1 1234
2 9
3 1777
4 129
```

#### 실행결과 1

```py
1 668 1234 4660
2 0 9 9
3 1023 1777 6007
4 0 129 297
```

<br>

### ⌨️ 문제 풀이

1.  16진수와 10진수는 어떤 숫자가 들어와도 해석되지만, **8진수는 8이나 9가 들어 있으면 해석할 수 없다.**

2.  그래서 먼저 각 자리를 보며 8 이상인 숫자가 있는지 확인한다.

    ```py
    for chk in str(num):
        if int(chk) >= 8:
            onum = 0
            break
    ```

3.  해석할 수 있을 때만 8진수로 바꾼다. `int(문자열, 8)` 에 접두어를 붙여 넘겼다.

    ```py
    onum = int(('0o' + str(num)), 8)
    ```

4.  16진수는 조건이 없으므로 바로 `int(문자열, 16)` 으로 바꾼다.

5.  입력을 정수로 받았기 때문에 **앞의 0이 사라진다.** 0으로 시작할 수 있다는 조건이 있지만, 앞의 0은 어느 진법으로 해석하든 값에 영향을 주지 않는다.

6.  네 값을 형식 문자열로 한 번에 찍어 출력한다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

for step in range(int(stdin.readline().rstrip())):
    n, num = map(int, stdin.readline().rstrip().split())

    onum = True
    for chk in str(num):
        if int(chk) >= 8:
            onum = 0
            break

    if onum != 0:
        onum = int(('0o' + str(num)), 8)

    hnum = int('0x' + str(num), 16)
    print('{} {} {} {}'.format(n, onum, num, hnum))
```

<br>

### 💾 느낀점

진법 해석 자체는 내장 함수가 해 주고, 8진수로 가능한지 확인하는 부분만 직접 보면 되는 문제였다.
접두어를 붙여 `int` 에 넘기는 방식은 익숙해지면 편하지만, 접두어 없이 진법만 지정해도 되는 점은 기억해 둘 만하다.
