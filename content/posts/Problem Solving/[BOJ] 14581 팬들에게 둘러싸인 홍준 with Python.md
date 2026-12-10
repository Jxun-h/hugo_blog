---
author: ["Jxun-h"]
title: "[BOJ] 14581 팬들에게 둘러싸인 홍준 with Python"
date: "2026-12-10 09:10:20+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "구현", "문자열", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/14581" target="_blank">BOJ 14581 팬들에게 둘러싸인 홍준</a>

<br>

### 💡 조건

1.  홍준의 아이디가 주어진다. 길이는 20 이하이고 알파벳 대소문자와 숫자로만 이루어진다.

2.  선풍기 이모티콘은 `:fan:` 이고, 홍준의 이모티콘은 `:(아이디):` 다.

3.  **3 × 3** 으로, 가운데만 홍준이고 나머지 여덟 자리는 선풍기인 모양을 출력한다.

4.  **구현, 문자열 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
appa
```

#### 실행결과 1

```py
:fan::fan::fan:
:fan::appa::fan:
:fan::fan::fan:
```

#### 예제 2

```py
h0ngjun7
```

#### 실행결과 2

```py
:fan::fan::fan:
:fan::h0ngjun7::fan:
:fan::fan::fan:
```

<br>

### ⌨️ 문제 풀이

1.  출력이 세 줄로 고정이라 **문자열 하나에 모양을 그대로 적고** 가운데만 바꿔 넣으면 된다.

2.  여러 줄 문자열에 `{}` 자리를 하나 두고 `format` 으로 아이디를 끼워 넣었다.

    ```py
    print(""":fan::fan::fan:
    :fan::{}::fan:
    :fan::fan::fan:""".format(stdin.readline().rstrip()))
    ```

3.  아이디 앞뒤의 콜론은 모양의 일부이므로 서식 자리 바깥에 그대로 적는다.

4.  입력 끝의 개행을 떼지 않으면 가운데 줄이 끊어지므로 `rstrip()` 이 필요하다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

# n, k, p, x = map(int, stdin.readline().split())

print(""":fan::fan::fan:
:fan::{}::fan:
:fan::fan::fan:""".format(stdin.readline().rstrip()))
```

<br>

### 💾 느낀점

출력 모양이 고정된 문제는 여러 줄 문자열을 그대로 쓰는 쪽이 가장 틀릴 일이 없었다.
콜론이 많아 눈으로 세기 어려운 만큼, 예제와 한 글자씩 맞춰 보고 제출했다.
