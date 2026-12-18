---
author: ["Jxun-h"]
title: "[Programmers] 시저 암호 with Python"
date: "2026-12-18 15:11:05+09:00"
description: ""
summary: ""
tags: ["PS", "문자열", "구현", "프로그래머스"]
categories: ["Algorithm"]
series: ["Programmers"]
ShowToc: false
---

<br>

## 📌 <a href="https://school.programmers.co.kr/learn/courses/30/lessons/12926" target="_blank">Programmers 12926 시저 암호</a>

<br>

### 💡 조건

1.  문자열 `s`의 각 알파벳을 거리 `n`만큼 밀어서 만든 시저 암호 문자열을 반환하는 문제다.

2.  `s`는 알파벳 소문자, 대문자, 공백으로만 이루어져 있으며 길이는 8,000 이하이다.

3.  `n`은 1 이상 25 이하의 자연수이고, `'z'`나 `'Z'`를 밀면 각각 `'a'`, `'A'`로 순환한다. 공백은 밀어도 그대로 공백이다.

4.  **문자열, 구현 유형의 문제**

<br>

### 🔖 예제 및 실행결과

| s | n | result |
| --- | --- | --- |
| "AB" | 1 | "BC" |
| "z" | 1 | "a" |
| "a B z" | 4 | "e F d" |

<br>

### ⌨️ 문제 풀이

1.  `a = [ord(x) for x in s]`로 문자열의 모든 문자를 아스키 코드 정수로 바꾸고, `n = n % 26`으로 이동 거리를 알파벳 개수 범위로 정규화한다.

2.  각 코드 값 `x`를 소문자(`97 <= x <= 122`), 대문자(`65 <= x <= 90`), 그 외(공백) 세 구간으로 나눈다.

    ```py
    if 97 <= x <= 122:
        if x + n > 122:
            answer += chr(x - 26 + n)
        else:
            answer += chr(x + n)
    ```

3.  `x + n`이 알파벳 끝(`122` 또는 `90`)을 넘어가면 `26`을 빼서 처음으로 되돌리고, 공백 등 나머지 문자는 `chr(x)` 그대로 `answer`에 붙여 반환한다.

<br>

### 🖥 소스 코드

```py
def solution(s, n):
    a = [ord(x) for x in s]
    answer = ''


    n = n%26
    for x in a:
        if 97 <= x <= 122:
            if x + n > 122:
                answer += chr(x - 26 + n)
            else:
                answer += chr(x + n)
        elif 65 <= x <= 90:
            if x + n > 90:
                answer += chr(x - 26 + n)
            else:
                answer += chr(x + n)
        else :
            answer += chr(x)
    return answer
```

<br>

### 💾 느낀점

`ord()`와 `chr()`로 아스키 코드를 직접 계산하면서 소문자, 대문자, 공백을 분리해 처리하니 경계 넘김을 명확하게 제어할 수 있었다. `ord('a')`나 `ord('A')`를 기준으로 나머지 연산을 쓰면 매직 넘버 97, 122 등을 외우지 않아도 돼서 가독성이 더 좋아질 것 같다.
