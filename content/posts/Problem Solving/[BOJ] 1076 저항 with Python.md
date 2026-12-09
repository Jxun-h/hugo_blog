---
author: ["Jxun-h"]
title: "[BOJ] 1076 저항 with Python"
date: "2026-12-09 11:07:10+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "구현", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/1076" target="_blank">BOJ 1076 저항</a>

<br>

### 💡 조건

1.  저항은 색 세 개로 값을 나타낸다.
    **앞의 두 색은 숫자**, **마지막 색은 곱할 값**이다.

2.  색과 숫자의 대응은 black 0, brown 1, red 2, orange 3, yellow 4,
    green 5, blue 6, violet 7, grey 8, white 9 다.

3.  곱은 그 숫자만큼의 10의 거듭제곱이다.

4.  예를 들어 yellow, violet, red 면 47 × 100 = 4,700 이다.

5.  **구현 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
yellow
violet
red
```

#### 실행결과 1

```py
4700
```

#### 예제 2

```py
orange
red
blue
```

#### 실행결과 2

```py
32000000
```

#### 예제 3

```py
white
white
white
```

#### 실행결과 3

```py
99000000000
```

<br>

### ⌨️ 문제 풀이

1.  색 목록을 한 번만 적어 두고, **숫자 표와 곱 표를 모두 거기서 만든다.**
    순서가 곧 값이기 때문에 인덱스를 그대로 쓰면 된다.

    ```py
    values = {color[x]: x for x in range(10)}
    g = {color[x]: 10 ** x for x in range(10)}
    ```

2.  표를 두 번 적지 않아도 되고, 오타가 생길 자리도 줄어든다.

3.  앞의 두 색은 **숫자를 이어 붙여** 두 자리 수를 만든다.
    `4` 와 `7` 이면 `47` 이다.

4.  이어 붙인 문자열을 정수로 바꾸고 마지막 색의 곱을 곱해 출력한다.

    ```py
    res = int(res)
    print(res * g[stdin.readline().rstrip()])
    ```

5.  첫 색이 black이면 `0`으로 시작하지만, `int()` 로 바꾸면서 자연히 정리된다.

6.  두 색을 받는 반복문에 조건 분기가 남아 있는데, 양쪽이 같은 일을 해서 결과에는 영향이 없다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

color = ['black', 'brown', 'red', 'orange', 'yellow', 'green', 'blue', 'violet', 'grey', 'white']
values = {color[x]: x for x in range(10)}
g = {color[x]: 10 ** x for x in range(10)}

res = ''
for _ in range(2):
    data = values[stdin.readline().rstrip()]
    if res != '' and data != 0:
        res += str(data)
    else:
        res += str(data)

res = int(res)
print(res * g[stdin.readline().rstrip()])
```

<br>

### 💾 느낀점

표가 세 열이지만 **첫 열의 순서가 나머지 두 열을 모두 결정**한다는 점을 알아채면 표를 한 번만 적으면 된다.
자릿수를 만드는 부분을 수 계산이 아니라 문자열 이어 붙이기로 처리한 것도 간단해서 좋았다.
