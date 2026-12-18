---
author: ["Jxun-h"]
title: "[Programmers] 문자열 곱하기 with Python"
date: "2026-12-18 15:00:40+09:00"
description: ""
summary: ""
tags: ["PS", "문자열", "구현", "프로그래머스"]
categories: ["Algorithm"]
series: ["Programmers"]
ShowToc: false
---

<br>

## 📌 <a href="https://school.programmers.co.kr/learn/courses/30/lessons/181940" target="_blank">Programmers 181940 문자열 곱하기</a>

<br>

### 💡 조건

1.  문자열 `my_string` 과 정수 `k` 가 주어진다.

2.  `my_string` 을 `k` 번 반복해서 이어 붙인 문자열을 반환한다.

3.  제한사항은 `1 ≤ my_string의 길이 ≤ 100`, `1 ≤ k ≤ 100` 이며 `my_string` 은 영소문자로만 이루어져 있다.

4.  **문자열, 구현 유형의 문제**

<br>

### 🔖 예제 및 실행결과

| my_string | k | result |
| --- | --- | --- |
| "string" | 3 | "stringstringstring" |
| "love" | 10 | "lovelovelovelovelovelovelovelovelovelove" |

<br>

### ⌨️ 문제 풀이

1.  파이썬의 문자열 반복 연산자 `*` 를 사용해 `my_string` 을 `k` 번 반복한 문자열을 만든다.

    ```py
    answer = my_string * k
    ```

2.  만들어진 문자열 `answer` 를 반환한다.

<br>

### 🖥 소스 코드

```py
def solution(my_string, k):
    answer = my_string * k
    return answer
```

<br>

### 💾 느낀점

파이썬에서는 문자열에 정수를 곱하는 것만으로 반복 문자열을 만들 수 있어 반복문을 돌릴 필요가 없었다. 언어의 기본 연산자를 익히기에 딱 좋은 입문 문제였다.
