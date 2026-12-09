---
author: ["Jxun-h"]
title: "[BOJ] 6321 IBM 빼기 1 with Python"
date: "2026-12-09 10:18:00+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "문자열", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/6321" target="_blank">BOJ 6321 IBM 빼기 1</a>

<br>

### 💡 조건

1.  컴퓨터 이름이 주어지면 **각 글자를 알파벳 다음 순서로** 바꿔 출력한다.

2.  `Z` 의 다음 순서는 `A` 다.

3.  이름은 최대 50글자이고 대문자로만 이루어진다.

4.  출력할 때 각 이름은 `String #i` 줄 뒤에 오고, **이름 사이에는 빈 줄**을 하나씩 넣는다.

5.  **문자열 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
2
HAL
SWERC
```

#### 실행결과 1

```py
String #1
IBM

String #2
TXFSD
```

<br>

### ⌨️ 문제 풀이

1.  글자를 한 칸 밀어야 하므로 `ord` 로 코드 값을 구해 1을 더한다.

2.  `Z` 는 코드 값이 90이라 1을 더하면 91이 된다.
    그 경우에만 `A` 의 코드 값인 65로 되돌린다.

    ```py
    temp = ord(j) + 1 if ord(j) + 1 < 91 else 65
    answer += chr(temp)
    ```

3.  조건식을 한 줄로 적으면 "91보다 작으면 그대로, 아니면 처음으로"라는 규칙이 그대로 보인다.

4.  번호가 1부터 시작하므로 반복 범위도 1부터 잡아 `String #{}` 에 그대로 끼워 넣는다.

5.  이름 사이의 빈 줄은 출력할 때 개행을 하나 더 붙여 만든다.

    ```py
    print(answer, '\n')
    ```

<br>

### 🖥 소스 코드

```py
from sys import stdin

for i in range(1, int(stdin.readline()) + 1):
    print('String #{}'.format(i))
    string = stdin.readline().rstrip()
    answer = ''
    for j in string:
        temp = ord(j) + 1 if ord(j) + 1 < 91 else 65
        answer += chr(temp)
    print(answer, '\n')
```

<br>

### 💾 느낀점

`Z` 다음이 `A` 로 돌아온다는 조건 하나 때문에 코드 값을 직접 다루게 됐다.
26으로 나눈 나머지를 쓰는 방법도 있지만, 경계가 한 글자뿐이라 조건식으로 적는 편이 읽기 쉬웠다.
