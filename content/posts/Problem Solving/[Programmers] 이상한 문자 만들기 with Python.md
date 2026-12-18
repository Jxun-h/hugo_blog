---
author: ["Jxun-h"]
title: "[Programmers] 이상한 문자 만들기 with Python"
date: "2026-12-18 15:11:15+09:00"
description: ""
summary: ""
tags: ["PS", "문자열", "구현", "프로그래머스"]
categories: ["Algorithm"]
series: ["Programmers"]
ShowToc: false
---

<br>

## 📌 <a href="https://school.programmers.co.kr/learn/courses/30/lessons/12930" target="_blank">Programmers 12930 이상한 문자 만들기</a>

<br>

### 💡 조건

1.  하나 이상의 공백으로 구분된 단어들로 이루어진 문자열 `s`에서, **각 단어별**로 짝수 번째 알파벳은 대문자, 홀수 번째 알파벳은 소문자로 바꾼 문자열을 반환하는 문제다.

2.  문자열 전체 인덱스가 아니라 **공백을 기준으로 나눈 단어별 인덱스**로 판단해야 하며, 첫 번째 글자는 0번째(짝수)로 본다.

3.  **문자열, 구현 유형의 문제**

<br>

### 🔖 예제 및 실행결과

| s | return |
| --- | --- |
| "try hello world" | "TrY HeLlO WoRlD" |

<br>

### ⌨️ 문제 풀이

1.  `a = s.split(" ")`로 공백 문자 하나를 기준으로 문자열을 분리한다.  
    `split()` 대신 `split(" ")`을 써서 연속된 공백이 빈 문자열 토큰으로 유지되도록 한다.

2.  각 단어 `a[step]`을 문자 리스트 `b = list(a[step])`로 바꾸고, 내부 인덱스 `catch`가 짝수면 `upper()`, 홀수면 `lower()`로 변환해 `answer`에 붙인다.

    ```py
    for catch in range(len(b)):
        if catch % 2 == 0:
            b[catch] = b[catch].upper()
        else:
            b[catch] = b[catch].lower()
        answer += b[catch]
    ```

3.  마지막 단어가 아닐 때(`if step < len(a) - 1`) 공백 `" "`을 다시 끼워 넣어 원래 공백 구조를 그대로 복원한다.

<br>

### 🖥 소스 코드

```py
def solution(s):
    a = s.split(" ")
    answer = ""
    for step in range(len(a)):
        b = list(a[step])
        for catch in range(len(b)):
            if catch % 2 == 0:
                b[catch] = b[catch].upper()
            else:
                b[catch] = b[catch].lower()
            answer += b[catch]
        if step < len(a) - 1:
            answer += " "

    return answer
```

<br>

### 💾 느낀점

공백이 여러 개 연속으로 들어오는 경우를 놓치기 쉬운데, `split(" ")`으로 쪼개고 단어 사이에 공백을 다시 넣어 주니 원본 공백이 보존됐다. 문자열을 매번 `+`로 이어 붙이는 대신 변환된 단어들을 모아 `" ".join(...)`으로 합치면 코드가 더 깔끔할 것 같다.
