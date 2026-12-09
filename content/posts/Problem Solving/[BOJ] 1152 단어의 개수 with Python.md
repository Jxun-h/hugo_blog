---
author: ["Jxun-h"]
title: "[BOJ] 1152 단어의 개수 with Python"
date: "2026-12-09 09:08:00+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "문자열", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/1152" target="_blank">BOJ 1152 단어의 개수</a>

<br>

### 💡 조건

1.  영어 대소문자와 공백으로 이루어진 문자열에서 **단어의 개수**를 센다.

2.  단어는 공백 하나로 구분되고 **공백이 연속해서 나오지는 않지만**,
    문자열이 **공백으로 시작하거나 끝날 수 있다.**

3.  문자열의 길이는 1,000,000을 넘지 않는다.

4.  **문자열 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
The Curious Case of Benjamin Button
```

#### 실행결과 1

```py
6
```

#### 예제 2

```py
The first character is a blank
```

#### 실행결과 2

```py
6
```

#### 예제 3

```py
The last character is a blank
```

#### 실행결과 3

```py
6
```

<br>

### ⌨️ 문제 풀이

1.  파이썬의 `split()` 은 **인자 없이 부르면** 앞뒤 공백과 연속 공백을 알아서 무시한다.
    그래서 나뉜 조각의 개수가 곧 단어 수다.

    ```py
    a = stdin.readline().rstrip().split()
    print(len(a))
    ```

2.  여기서 `split(' ')` 처럼 **구분자를 명시하면 안 된다.**
    그러면 앞뒤 공백 때문에 빈 문자열이 조각으로 들어가 개수가 어긋난다.

3.  이 문제의 함정은 전부 "앞뒤 공백"에 몰려 있는데, 인자 없는 `split()` 이 그것을 한 번에 처리한다.

4.  100만 자 입력도 0.1초 안쪽이었다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

a = stdin.readline().rstrip().split()
print(len(a))
```

<br>

### 💾 느낀점

`split()` 과 `split(' ')` 의 차이 하나로 맞고 틀리는 문제였다.
평소에 무심코 쓰던 함수의 기본 동작을 정확히 알아 두는 게 왜 중요한지 보여 준다.
