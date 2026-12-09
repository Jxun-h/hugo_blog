---
author: ["Jxun-h"]
title: "[BOJ] 10926 ？？! with Python"
date: "2026-12-09 11:17:30+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "구현", "문자열", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/10926" target="_blank">BOJ 10926 ??!</a>

<br>

### 💡 조건

1.  이미 존재하는 아이디가 주어진다.

2.  아이디 뒤에 **`??!`** 를 붙여 출력한다.

3.  아이디는 소문자로만 이루어지고 길이는 50자 이하다.

4.  **구현, 문자열 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
joonas
```

#### 실행결과 1

```py
joonas??!
```

#### 예제 2

```py
baekjoon
```

#### 실행결과 2

```py
baekjoon??!
```

<br>

### ⌨️ 문제 풀이

1.  문자열 덧셈이 곧 이어 붙이기이므로 한 줄이면 된다.

    ```py
    print(input() + '??!')
    ```

2.  `input()` 은 줄 끝의 개행을 떼어 주므로 따로 다듬지 않아도 된다.
    `stdin.readline()` 을 썼다면 `rstrip()` 이 필요했을 것이다.

3.  붙일 문자열에 특수 문자가 있지만 따옴표 안에서는 그냥 글자다.

4.  입력이 한 줄뿐이라 반복문도 필요 없다.

<br>

### 🖥 소스 코드

```py
print(input() + '??!')
```

<br>

### 💾 느낀점

입력 함수가 개행을 떼어 주느냐 아니냐에 따라 코드 길이가 달라지는 문제였다.
짧은 문제일수록 입력 방법의 차이가 그대로 드러난다.
