---
author: ["Jxun-h"]
title: "[BOJ] 10932 SHA-512 with Python"
date: "2026-12-09 10:28:35+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "문자열", "해시", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/10932" target="_blank">BOJ 10932 SHA-512</a>

<br>

### 💡 조건

1.  문자열 S가 주어지면 **SHA-512 해시값**을 출력한다.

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
40529e337a46dadc9473d7ed1b16c74868c996d79573c75784e6da37a51394abecfe26414e5097873c31de0dae0b1ef5dab7718d46aa629da3a72c80a0eeeef2
```

<br>

### ⌨️ 문제 풀이

1.  SHA-1·SHA-256 과 같은 자리에 `sha512` 를 넣으면 된다.

    ```py
    print(hashlib.sha512(str1.encode()).hexdigest())
    ```

2.  결과는 512비트라 16진수로 **128글자**가 나온다.
    한 줄이 꽤 길어지지만 출력 형식은 그대로다.

3.  입력 길이가 50 이하라 어떤 알고리즘을 쓰든 계산 시간은 문제가 되지 않는다.

4.  세 문제를 이어서 풀면서 바뀐 부분은 **함수 이름 하나**뿐이었다.

5.  `encode()` 와 `hexdigest()` 를 짝으로 기억해 두면 다른 해시 문제도 같은 틀로 풀린다.

<br>

### 🖥 소스 코드

```py
import hashlib
str1 = input().rstrip()
print(hashlib.sha512(str1.encode()).hexdigest())
```

<br>

### 💾 느낀점

같은 틀을 세 번 쓰면서 자연스럽게 손에 익었다.
알고리즘을 고르는 자리와 입출력을 다루는 자리가 분리돼 있다는 점이, 라이브러리 설계로서도 깔끔하게 느껴졌다.
