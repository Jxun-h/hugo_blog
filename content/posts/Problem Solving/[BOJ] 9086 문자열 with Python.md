---
author: ["Jxun-h"]
title: "[BOJ] 9086 문자열 with Python"
date: "2026-12-09 10:24:00+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "문자열", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/9086" target="_blank">BOJ 9086 문자열</a>

<br>

### 💡 조건

1.  문자열이 주어지면 **첫 글자와 마지막 글자**를 이어서 출력한다.

2.  테스트 케이스는 10개 이하다.

3.  문자열은 대문자로만 이루어지고 길이는 1000보다 작다.

4.  **문자열 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
3
ACDKJFOWIEGHE
O
AB
```

#### 실행결과 1

```py
AE
OO
AB
```

<br>

### ⌨️ 문제 풀이

1.  첫 글자는 `data[0]`, 마지막 글자는 **음수 인덱스** `data[-1]` 로 바로 꺼낼 수 있다.

    ```py
    print(data[0] + data[-1])
    ```

2.  길이를 구해 `len(data)-1` 로 접근할 필요가 없어서 식이 짧아진다.

3.  다만 **길이가 1인 경우**를 따로 봐야 한다.
    이때는 첫 글자와 마지막 글자가 같은 글자이므로 그 글자를 두 번 출력해야 한다.

    ```py
    if len(data) == 1:
        print(data * 2)
    ```

4.  사실 길이가 1이어도 `data[0] + data[-1]` 이 같은 결과를 내지만,
    조건을 나눠 적어 두면 의도가 분명해진다.

5.  `rstrip()` 으로 개행을 떼지 않으면 마지막 글자가 개행이 되어 버린다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

for _ in range(int(stdin.readline())):
    data = stdin.readline().rstrip()
    if len(data) == 1:
        print(data * 2)
    else:
        print(data[0] + data[-1])
```

<br>

### 💾 느낀점

음수 인덱스 덕분에 마지막 글자를 꺼내는 데 길이가 필요 없었다.
길이가 1인 경우는 식이 알아서 처리해 주지만, 눈에 보이게 적어 두는 편이 나중에 읽기 좋다고 생각했다.
