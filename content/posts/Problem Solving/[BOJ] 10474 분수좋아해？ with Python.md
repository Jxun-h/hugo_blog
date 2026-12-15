---
author: ["Jxun-h"]
title: "[BOJ] 10474 분수좋아해？ with Python"
date: "2026-12-15 19:05:00+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "수학", "사칙연산", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/10474" target="_blank">BOJ 10474 분수좋아해?</a>

<br>

### 💡 조건

1.  가분수(분자 ≥ 분모)를 **대분수**로 바꿔 출력한다.

2.  `정수부 나머지 / 분모` 형식이고, **기약분수로 줄이지 않는다.**

3.  `0 0` 이 들어오면 입력이 끝난다.

4.  **수학, 사칙연산 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
27 12
2460000 98400
3 4000
0 0
```

#### 실행결과 1

```py
2 3 / 12
25 0 / 98400
0 3 / 4000
```

<br>

### ⌨️ 문제 풀이

1.  정수부는 **몫**, 분자로 남는 것은 **나머지**다. 분모는 그대로 둔다.

    ```py
    print('{} {} / {}'.format(a // b, a % b, b))
    ```

2.  약분하지 말라는 조건이 있어 최대공약수를 구할 필요가 없다.

3.  분자가 분모로 나누어떨어지면 나머지가 0으로 출력된다. 예제에도 그 경우가 있다.

4.  두 수가 모두 0이면 멈춘다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

while 1:
    a, b = map(int, stdin.readline().rstrip().split())

    if a == b == 0:
        break

    else:
        print('{} {} / {}'.format(a // b, a % b, b))
```

<br>

### 💾 느낀점

약분하지 말라는 조건 덕분에 몫과 나머지만 구하면 끝나는 문제였다.
조건을 먼저 읽지 않았다면 습관적으로 최대공약수를 구했을 것 같다.
