---
author: ["Jxun-h"]
title: "[Programmers] 덧셈식 출력하기 with Python"
date: "2026-12-18 15:01:15+09:00"
description: ""
summary: ""
tags: ["PS", "사칙연산", "구현", "프로그래머스"]
categories: ["Algorithm"]
series: ["Programmers"]
ShowToc: false
---

<br>

## 📌 <a href="https://school.programmers.co.kr/learn/courses/30/lessons/181947" target="_blank">Programmers 181947 덧셈식 출력하기</a>

<br>

### 💡 조건

1.  두 정수 `a`, `b` 가 공백으로 구분되어 표준 입력으로 주어진다.

2.  `a + b = c` 형태의 덧셈식을 출력한다.

3.  제한사항은 `1 ≤ a, b ≤ 100` 이다.

4.  **사칙연산, 구현 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```text
4 5
```

#### 실행결과 1

```text
4 + 5 = 9
```

<br>

### ⌨️ 문제 풀이

1.  `map(int, input().strip().split(' '))` 으로 두 정수를 입력받아 `a`, `b` 에 저장한다.

2.  `"{} + {} = {}".format(a, b, a+b)` 로 형식에 맞춰 문자열을 완성한 뒤 출력한다.

    ```py
    a, b = map(int, input().strip().split(' '))
    print("{} + {} = {}".format(a, b, a+b))
    ```

<br>

### 🖥 소스 코드

```py
a, b = map(int, input().strip().split(' '))
print("{} + {} = {}".format(a, b, a+b))
```

<br>

### 💾 느낀점

두 정수를 받아 지정된 포맷에 맞춰 식을 출력하는 기초 입출력 문제였다. 연산자 앞뒤의 공백을 정확히 맞추기 위해 문자열 포매팅을 사용하니 실수 없이 정리됐다.
