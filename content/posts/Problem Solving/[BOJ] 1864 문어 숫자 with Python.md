---
author: ["Jxun-h"]
title: "[BOJ] 1864 문어 숫자 with Python"
date: "2026-12-09 09:38:00+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "문자열", "수학", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/1864" target="_blank">BOJ 1864 문어 숫자</a>

<br>

### 💡 조건

1.  문어 숫자는 **8진법**이고, 각 기호가 정해진 값에 대응한다.
    `-`=0, 역슬래시=1, `(`=2, `@`=3, `?`=4, `>`=5, `&`=6, `%`=7, `/`=**-1**

2.  한 줄에 하나씩 문어 숫자가 주어지고, 대응하는 **십진수**를 출력한다.

3.  각 숫자는 기호 1개 이상 8개 이하로 이루어지며, `#` 이 들어오면 입력을 끝낸다.

4.  **문자열, 구현 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
(@&
?/--
/(\
?
#
```

#### 실행결과 1

```py
158
1984
-47
4
```

<br>

### ⌨️ 문제 풀이

1.  기호와 값의 대응은 사전 `match_dict` 하나로 끝난다.
    음수 기호 `/` 도 값이 -1 일 뿐 처리 방식은 똑같다.

2.  8진법이므로 **뒤에서 몇 번째 자리인지**에 따라 `8 ** y` 를 곱해 더하면 된다.
    앞에서부터 읽으면서 동시에 뒤에서부터의 자리수를 알아야 하는데,
    `zip` 으로 **정방향 인덱스와 역방향 인덱스를 짝지어** 돌린다.

    ```py
    for x, y in zip(range(len(string)), reversed(range(len(string)))):
        a = match_dict[string[x]]
        result += a * (8 ** y)
    ```

3.  `x` 가 0일 때 `y` 는 길이-1 이 되므로 맨 앞 기호에 가장 큰 자리값이 곱해진다.

4.  입력의 끝은 줄 수가 정해져 있지 않으므로 `while True` 로 읽다가 `#` 을 만나면 `break` 한다.

5.  기호 중에 역슬래시가 있어서 사전에 적을 때 **이스케이프**해야 한다는 점만 조심하면 된다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

match_dict ={
    '-': 0, '\\': 1, '(': 2,
    '@': 3, '?': 4, '>': 5,
    '&': 6, '%': 7, '/': -1
}

while True:
    string = stdin.readline().rstrip()
    result = 0

    if string == '#':
        break

    for x, y in zip(range(len(string)), reversed(range(len(string)))):
        a = match_dict[string[x]]
        result += a * (8 ** y)

    print(result)
```

<br>

### 💾 느낀점

음수 자릿값이 있는 진법은 처음 봤는데, 결국 자리값에 곱해 더하는 계산은 똑같아서 특별히 손댈 곳이 없었다.
앞뒤 인덱스를 `zip` 으로 한 번에 꺼내 쓰는 방식이 꽤 마음에 든다.
