---
author: ["Jxun-h"]
title: "[Programmers] 문자열 다루기 기본 with Python"
date: "2026-12-18 15:10:40+09:00"
description: ""
summary: ""
tags: ["PS", "문자열", "구현", "프로그래머스"]
categories: ["Algorithm"]
series: ["Programmers"]
ShowToc: false
---

<br>

## 📌 <a href="https://school.programmers.co.kr/learn/courses/30/lessons/12918" target="_blank">Programmers 12918 문자열 다루기 기본</a>

<br>

### 💡 조건

1.  길이 1 이상 8 이하인 문자열 `s`가 **길이가 4 또는 6**이고 **숫자로만 구성**되어 있는지 판별하는 문제다.

2.  `s`는 영문 알파벳 대소문자 또는 `0`~`9` 숫자로만 이루어져 있다.

3.  두 조건을 모두 만족하면 `True`, 그렇지 않으면 `False`를 반환한다.

4.  **문자열, 구현 유형의 문제**

<br>

### 🔖 예제 및 실행결과

| s | return |
| --- | --- |
| "a234" | false |
| "1234" | true |

<br>

### ⌨️ 문제 풀이

1.  문자열의 길이가 4 또는 6인지 `(len(s) == 4 or len(s) == 6)`으로 확인한다.

2.  문자열이 숫자로만 이루어져 있는지 파이썬 내장 메서드 `s.isnumeric()`으로 확인한다.

    ```py
    return (len(s) == 4 or len(s) == 6) and s.isnumeric()
    ```

3.  두 조건을 `and`로 묶은 불리언 값을 그대로 반환한다.

<br>

### 🖥 소스 코드

```py
def solution(s):
    return (len(s) == 4 or len(s) == 6) and s.isnumeric()
```

<br>

### 💾 느낀점

내장 메서드 `isnumeric()`을 활용하니 별도 반복문 없이 한 줄로 조건을 표현할 수 있었다. `or`와 `and`의 연산자 우선순위 때문에 길이 조건을 괄호로 감싸 준 부분이 중요했다.
