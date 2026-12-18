---
author: ["Jxun-h"]
title: "[BOJ] 26209 Intercepting Information with Python"
date: "2026-12-18 11:10:15+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "구현", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/26209" target="_blank">BOJ 26209 Intercepting Information</a>

<br>

### 💡 조건

1.  한 바이트를 구성하는 8개의 정수가 공백으로 구분되어 주어진다. 각 값은 `0`, `1`, 또는 읽기 실패를 뜻하는 `9` 다.

2.  모든 비트를 정상적으로 읽었으면(`9` 가 없으면) `S`, 하나라도 `9` 가 있으면 `F` 를 출력한다.

3.  **구현 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
0 0 1 1 0 1 0 1
```

#### 실행결과 1

```py
S
```

#### 예제 2

```py
0 0 1 9 0 1 0 1
```

#### 실행결과 2

```py
F
```

<br>

### ⌨️ 문제 풀이

1.  8개의 정수를 리스트로 입력받은 뒤 `in` 연산자로 `9` 가 포함되어 있는지 확인한다.

    ```py
    if 9 in list(map(int, input().split())):
        print("F")
    else:
        print("S")
    ```

2.  `9` 가 하나라도 들어 있으면 `"F"`, 없으면 `"S"` 를 출력한다.

<br>

### 🖥 소스 코드

```py
if 9 in list(map(int, input().split())):
    print("F")
else:
    print("S")
```

<br>

### 💾 느낀점

리스트 안에 실패 코드 `9` 가 있는지만 확인하면 끝나는 간단한 판별 문제였다.
파이썬의 `in` 연산자 덕분에 반복문 없이 조건문 한 줄로 깔끔하게 적었다.
