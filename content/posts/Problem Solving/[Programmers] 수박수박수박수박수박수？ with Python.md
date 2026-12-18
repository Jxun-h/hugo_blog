---
author: ["Jxun-h"]
title: "[Programmers] 수박수박수박수박수박수？ with Python"
date: "2026-12-18 15:10:55+09:00"
description: ""
summary: ""
tags: ["PS", "문자열", "구현", "프로그래머스"]
categories: ["Algorithm"]
series: ["Programmers"]
ShowToc: false
---

<br>

## 📌 <a href="https://school.programmers.co.kr/learn/courses/30/lessons/12922" target="_blank">Programmers 12922 수박수박수박수박수박수?</a>

<br>

### 💡 조건

1.  길이가 `n`이고 `"수박수박수박수..."` 패턴을 반복하는 문자열을 반환하는 문제다.

2.  `n`은 10,000 이하의 자연수이다.

3.  **문자열, 구현 유형의 문제**

<br>

### 🔖 예제 및 실행결과

| n | return |
| --- | --- |
| 3 | "수박수" |
| 4 | "수박수박" |

<br>

### ⌨️ 문제 풀이

1.  빈 문자열 `answer = ''`을 준비하고 `step`을 `0`부터 `n - 1`까지 순회한다.

2.  `step % 2 == 0`이면 `'수'`, 홀수이면 `'박'`을 `answer` 뒤에 이어 붙인다.

    ```py
    for step in range(n):
        if step % 2==0:
            answer += '수'
        else:
            answer += '박'
    ```

3.  반복이 끝나면 완성된 `answer`를 반환한다.

<br>

### 🖥 소스 코드

```py
def solution(n):
    answer = ''
    for step in range(n):
        if step % 2==0:
            answer += '수'
        else:
            answer += '박'

    return answer
```

<br>

### 💾 느낀점

인덱스의 홀짝 여부에 따라 두 글자를 번갈아 붙이면 바로 풀리는 문제였다. `"수박" * (n // 2) + "수" * (n % 2)`처럼 문자열 곱셈을 이용하면 반복문 없이도 더 빠르게 만들 수 있을 것 같다.
