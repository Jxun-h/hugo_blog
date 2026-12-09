---
author: ["Jxun-h"]
title: "[BOJ] 1284 집 주소 with Python"
date: "2026-12-09 17:16:35+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "구현", "문자열", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/1284" target="_blank">BOJ 1284 집 주소</a>

<br>

### 💡 조건

1.  호수판에 들어갈 숫자 N이 주어진다. (1 ≤ N ≤ 9999)

2.  숫자 하나가 차지하는 너비는 **1은 2cm, 0은 4cm, 나머지는 3cm** 다.

3.  **숫자 사이마다 1cm**, **양쪽 경계와 숫자 사이에 각각 1cm** 의 여백이 들어간다.

4.  입력은 여러 줄로 주어지며 **0이 들어오면 종료**한다.

5.  **구현, 문자열 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
120
5611
100
0
```

#### 실행결과 1

```py
13
15
14
```

<br>

### ⌨️ 문제 풀이

1.  너비는 **여백의 합**과 **숫자들의 너비 합**으로 나눠 생각하면 간단해진다.

2.  여백은 양쪽 경계 2cm와 숫자 사이 `길이 - 1` 개를 더한 값이라 먼저 넣어 두었다.

    ```py
    length = 2 + len(n) - 1
    ```

3.  그다음 숫자를 한 글자씩 보며 1이면 2, 0이면 4, 나머지는 3을 더한다.

4.  수를 문자열로 받았기 때문에 자릿수를 세는 일도, 자리를 떼는 일도 그대로 된다.

5.  입력이 `0` 인 줄을 만나면 반복을 멈춘다. N이 1 이상이라 0을 종료 표시로 써도 겹치지 않는다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

while True:
    n = stdin.readline().rstrip()
    if n != '0':
        length = 2 + len(n) - 1

        for step in n:
            if step == '1':
                length += 2
            elif step == '0':
                length += 4
            else:
                length += 3

        print(length)
    else:
        break
```

<br>

### 💾 느낀점

규칙을 그대로 옮기면 되는 문제인데, 여백을 먼저 계산해 두고 숫자 너비를 더하는 식으로 나누니 헷갈릴 일이 없었다.
숫자를 문자열로 다루는 쪽이 자릿수 처리에서 훨씬 편하다는 걸 다시 확인했다.
