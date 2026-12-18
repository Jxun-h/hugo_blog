---
author: ["Jxun-h"]
title: "[BOJ] 25314 코딩은 체육과목 입니다 with Python"
date: "2026-12-18 10:57:20+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "구현", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/25314" target="_blank">BOJ 25314 코딩은 체육과목 입니다</a>

<br>

### 💡 조건

1.  4의 배수인 정수 **N** (4 ≤ N ≤ 1,000)이 주어진다.

2.  4바이트마다 `long` 을 하나씩 붙이고 마지막에 `int` 를 붙인 자료형 이름을 출력한다.

3.  **구현 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
4
```

#### 실행결과 1

```py
long int
```

#### 예제 2

```py
20
```

#### 실행결과 2

```py
long long long long long int
```

<br>

### ⌨️ 문제 풀이

1.  기본 단위 문자열 `s = 'long '` 과 반복 횟수 `n = int(input()) // 4` 를 구한다.

2.  문자열 곱셈 `s *= n` 으로 `'long '` 을 `n` 번 이어 붙인 뒤 끝에 `'int'` 를 더해 출력한다.

    ```py
    s = 'long '
    n = int(input()) // 4
    s *= n
    print(s + 'int')
    ```

<br>

### 🖥 소스 코드

```py
s = 'long '
n = int(input()) // 4
s *= n
print(s + 'int')
```

<br>

### 💾 느낀점

`'long '` 뒤에 공백까지 포함해서 `N // 4` 번 반복하고 `'int'` 를 붙이면 띄어쓰기 처리가 한 번에 끝난다.
파이썬 문자열 곱셈 덕분에 반복문 없이 간결하게 작성할 수 있었다.
