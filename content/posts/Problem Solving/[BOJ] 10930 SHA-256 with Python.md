---
author: ["Jxun-h"]
title: "[BOJ] 10930 SHA-256 with Python"
date: "2026-12-09 10:28:30+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "문자열", "해시", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/10930" target="_blank">BOJ 10930 SHA-256</a>

<br>

### 💡 조건

1.  문자열 S가 주어지면 **SHA-256 해시값**을 출력한다.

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
9944e1862efbb2a4e2486392dc6701896416b251eccdecb8332deb7f4cf2a857
```

<br>

### ⌨️ 문제 풀이

1.  `hashlib` 은 알고리즘마다 같은 모양의 함수를 제공한다.
    그래서 SHA-1 에서 함수 이름만 `sha256` 으로 바꾸면 된다.

    ```py
    print(hashlib.sha256(str1.encode()).hexdigest())
    ```

2.  입력을 `encode()` 로 바이트로 바꾸고 `hexdigest()` 로 16진수 문자열을 얻는 흐름은 같다.

3.  SHA-256 은 결과가 256비트라 16진수로 **64글자**가 나온다.
    이름의 숫자가 곧 결과 길이(비트)다.

4.  길이만 다를 뿐 쓰는 방법이 같아서, 한 번 익혀 두면 알고리즘이 바뀌어도 그대로 쓸 수 있다.

5.  여기서도 `rstrip()` 으로 개행을 떼야 값이 맞는다.

<br>

### 🖥 소스 코드

```py
import hashlib
str1 = input().rstrip()
print(hashlib.sha256(str1.encode()).hexdigest())
```

<br>

### 💾 느낀점

앞서 푼 SHA-1 문제와 바뀐 것이 함수 이름 하나뿐이었다.
라이브러리가 알고리즘별로 같은 모양의 함수를 주면 쓰는 쪽이 얼마나 편해지는지 보여 주는 예라고 생각했다.
