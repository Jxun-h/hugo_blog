---
author: ["Jxun-h"]
title: "[BOJ] 10928 SHA-1 with Python"
date: "2026-12-09 10:28:25+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "문자열", "해시", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/10928" target="_blank">BOJ 10928 SHA-1</a>

<br>

### 💡 조건

1.  문자열 S가 주어지면 **SHA-1 해시값**을 출력한다.

2.  S는 알파벳 대소문자와 숫자로만 이루어지고 길이는 최대 50이다.

3.  **문자열, 해시 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
Baekjoon
```

#### 실행결과 1

```py
a25cdb0b8ead2861a3ef2c48cdc15517994ab278
```

<br>

### ⌨️ 문제 풀이

1.  해시 함수를 직접 구현할 필요는 없다.
    파이썬 표준 라이브러리 `hashlib` 에 이미 들어 있다.

2.  해시는 **바이트**를 입력으로 받으므로 문자열을 먼저 `encode()` 로 바꾼다.
    이 과정을 빠뜨리면 형이 맞지 않는다는 오류가 난다.

    ```py
    hashlib.sha1(str1.encode())
    ```

3.  결과를 사람이 읽는 16진수 문자열로 얻으려면 `hexdigest()` 를 쓴다.
    `digest()` 는 바이트를 그대로 돌려주므로 출력 형식이 맞지 않는다.

    ```py
    print(hashlib.sha1(str1.encode()).hexdigest())
    ```

4.  SHA-1 의 결과는 160비트라 16진수로 **40글자**가 나온다.

5.  입력의 개행이 섞이면 전혀 다른 값이 되므로 `rstrip()` 을 반드시 걸어야 한다.

<br>

### 🖥 소스 코드

```py
import hashlib
str1 = input().rstrip()
print(hashlib.sha1(str1.encode()).hexdigest())
```

<br>

### 💾 느낀점

직접 구현하면 긴 문제지만, 표준 라이브러리를 쓰면 세 줄로 끝났다.
해시는 입력이 한 글자만 달라져도 값이 완전히 바뀌기 때문에, 개행을 떼는 것이 사실상 유일한 함정이었다.
