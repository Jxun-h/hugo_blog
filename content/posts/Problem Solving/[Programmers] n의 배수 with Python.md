---
author: ["Jxun-h"]
title: "[Programmers] n의 배수 with Python"
date: "2026-12-18 15:00:25+09:00"
description: ""
summary: ""
tags: ["PS", "수학", "구현", "프로그래머스"]
categories: ["Algorithm"]
series: ["Programmers"]
ShowToc: false
---

<br>

## 📌 <a href="https://school.programmers.co.kr/learn/courses/30/lessons/181937" target="_blank">Programmers 181937 n의 배수</a>

<br>

### 💡 조건

1.  정수 `num` 과 `n` 이 매개변수로 주어진다.

2.  `num` 이 `n` 의 배수이면 `1`, 배수가 아니라면 `0` 을 반환한다.

3.  제한사항은 `2 ≤ num ≤ 100`, `2 ≤ n ≤ 9` 이다.

4.  **수학, 구현 유형의 문제**

<br>

### 🔖 예제 및 실행결과

| num | n | result |
| --- | --- | --- |
| 98 | 2 | 1 |
| 34 | 3 | 0 |

<br>

### ⌨️ 문제 풀이

1.  `num % n == 0` 으로 `num` 이 `n` 으로 나누어떨어지는지 검사한다.

2.  조건부 표현식을 사용해 나누어떨어지면 `1`, 아니면 `0` 을 `answer` 에 대입한다.

    ```py
    answer = 1 if num % n == 0 else 0
    ```

3.  구한 `answer` 를 반환한다.

<br>

### 🖥 소스 코드

```py
def solution(num, n):
    answer = 1 if num % n == 0 else 0
    return answer
```

<br>

### 💾 느낀점

나머지 연산의 가장 기본적인 활용을 연습하는 문제였다. 파이썬에서 불리언을 바로 정수로 바꿀 수도 있지만, 조건부 표현식으로 1과 0을 명시하는 편이 의도가 분명한 것 같다.
