---
author: ["Jxun-h"]
title: "[Programmers] 문자열 출력하기 with Python"
date: "2026-12-18 15:01:40+09:00"
description: ""
summary: ""
tags: ["PS", "구현", "입출력", "프로그래머스"]
categories: ["Algorithm"]
series: ["Programmers"]
ShowToc: false
---

<br>

## 📌 <a href="https://school.programmers.co.kr/learn/courses/30/lessons/181952" target="_blank">Programmers 181952 문자열 출력하기</a>

<br>

### 💡 조건

1.  문자열 `str` 이 첫째 줄에 공백 없이 한 줄로 주어진다.

2.  입력받은 `str` 을 그대로 출력한다.

3.  제한사항은 `1 ≤ str의 길이 ≤ 1,000,000` 이다.

4.  **구현, 입출력 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```text
HelloWorld!
```

#### 실행결과 1

```text
HelloWorld!
```

<br>

### ⌨️ 문제 풀이

1.  `input()` 으로 한 줄의 문자열을 입력받아 `str` 에 저장한다.

2.  `print(str)` 로 입력받은 문자열을 그대로 출력한다.

    ```py
    str = input()
    print(str)
    ```

<br>

### 🖥 소스 코드

```py
str = input()
print(str)
```

<br>

### 💾 느낀점

표준 입력으로 문자열을 받아 그대로 출력하는 가장 기본적인 입출력 문제였다. 코딩 기초 트레이닝의 첫 단계인 만큼 입출력 형식만 가볍게 확인하고 넘어갔다.
