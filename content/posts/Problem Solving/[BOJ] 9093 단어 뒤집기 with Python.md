---
author: ["Jxun-h"]
title: "[BOJ] 9093 단어 뒤집기 with Python"
date: "2026-12-09 10:25:00+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "문자열", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/9093" target="_blank">BOJ 9093 단어 뒤집기</a>

<br>

### 💡 조건

1.  문장이 주어지면 **단어를 모두 뒤집어** 출력한다.

2.  단, **단어의 순서는 바꾸지 않는다.**

3.  단어의 길이는 최대 20, 문장의 길이는 최대 1000이고 단어 사이에는 공백이 하나 있다.

4.  **문자열 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
2
I am happy today
We want to win the first prize
```

#### 실행결과 1

```py
I ma yppah yadot
eW tnaw ot niw eht tsrif ezirp
```

<br>

### ⌨️ 문제 풀이

1.  단어 단위로 뒤집는 것이므로 먼저 `split()` 으로 **단어를 나눈다.**
    공백이 하나씩이라 따로 정리할 것이 없다.

2.  단어 하나를 뒤집을 때는 `reversed` 로 거꾸로 꺼내 리스트로 만든다.

    ```py
    data = list(reversed(s))
    ```

3.  출력할 때 `sep=''` 로 글자 사이를 붙이고, `end=' '` 로 단어 사이에 공백을 둔다.

    ```py
    print(*data, sep='', end=' ')
    ```

4.  단어를 나온 순서대로 처리하므로 **순서는 저절로 유지**된다.

5.  한 줄이 끝나면 `print()` 로 줄을 바꿔 다음 테스트 케이스와 구분한다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

for _ in range(int(stdin.readline())):
    for s in list(stdin.readline().split()):
        data = list(reversed(s))
        print(*data, sep='', end=' ')
    print()
```

<br>

### 💾 느낀점

단어 단위로 자르고 각각을 뒤집는 두 단계로 나누니 할 일이 분명해졌다.
`print` 의 `sep` 와 `end` 를 같이 쓰면 이어 붙이는 코드를 아예 쓰지 않아도 된다는 걸 다시 확인했다.
