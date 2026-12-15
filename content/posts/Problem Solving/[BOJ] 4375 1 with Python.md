---
author: ["Jxun-h"]
title: "[BOJ] 4375 1 with Python"
date: "2026-12-15 20:36:25+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "수학", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/4375" target="_blank">BOJ 4375 1</a>

<br>

### 💡 조건

1.  2와 5로 나누어떨어지지 않는 정수 **n**이 주어진다.

2.  **모든 자릿수가 1인 n의 배수** 중 가장 작은 수의 **자릿수**를 출력한다.

3.  n은 10,000 이하이고, 입력은 파일 끝까지 이어진다.

4.  **수학 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
3
7
9901
```

#### 실행결과 1

```py
3
6
12
```

<br>

### ⌨️ 문제 풀이

1.  1, 11, 111, ... 을 차례로 만들어 n으로 나누어떨어지는지 확인한다.

    ```py
    res = '1'
    while int(res) % n != 0:
        res += '1'
    print(len(res))
    ```

2.  n이 2나 5로 나누어떨어지지 않으므로 **답이 반드시 존재한다.**
    나머지가 반복되기 전에 0이 되기 때문이다.

3.  제출한 코드는 자릿수를 **문자열로 늘려** 매번 정수로 바꾼다.
    자릿수가 커지면 그 변환이 점점 무거워진다.

4.  **나머지만 들고 다니면** 훨씬 가볍다.
    `r = (r * 10 + 1) % n` 을 반복하며 r이 0이 되는 횟수를 세면 된다.

5.  나머지는 n가지뿐이므로 늦어도 n번 안에 끝난다.

<br>

### 🖥 소스 코드

```py
from sys import stdin


while 1:
    n = stdin.readline().rstrip()
    if not n:
        break
    n = int(n)
    res = '1'

    while int(res) % n != 0:
        res += '1'

    print(len(res))
```

<br>

### 💾 느낀점

문자열을 늘려 가는 방식은 직관적이지만 자릿수가 커지면 불리하다.
나머지만 갱신하는 방법을 알고 나면 메모리도 시간도 거의 들지 않아서, 같은 문제의 좋은 비교가 됐다.
