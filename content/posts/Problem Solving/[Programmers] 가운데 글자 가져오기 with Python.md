---
author: ["Jxun-h"]
title: "[Programmers] 가운데 글자 가져오기 with Python"
date: "2026-12-18 15:10:05+09:00"
description: ""
summary: ""
tags: ["PS", "문자열", "구현", "프로그래머스"]
categories: ["Algorithm"]
series: ["Programmers"]
ShowToc: false
---

<br>

## 📌 <a href="https://school.programmers.co.kr/learn/courses/30/lessons/12903" target="_blank">Programmers 12903 가운데 글자 가져오기</a>

<br>

### 💡 조건

1.  길이가 1 이상 100 이하인 문자열 `s`의 가운데 글자를 반환하는 문제다.

2.  단어의 길이가 **홀수**면 가운데 한 글자를, **짝수**면 가운데 두 글자를 반환한다.

3.  **문자열, 구현 유형의 문제**

<br>

### 🔖 예제 및 실행결과

| s | return |
| --- | --- |
| "abcde" | "c" |
| "qwer" | "we" |

<br>

### ⌨️ 문제 풀이

1.  문자열 `s`를 `answer = list(s)`로 리스트로 바꾼 뒤, `len_check = len(answer) % 2`로 길이가 짝수인지 홀수인지 판별한다.

2.  가운데 기준 인덱스 `step = int(len(answer) / 2)`를 구한다.

    ```py
    if len_check == 0:
        result = answer[step-1]
        result += answer[step]
    else:
        result = answer[step]
    ```

3.  길이가 짝수(`len_check == 0`)이면 `answer[step-1]`과 `answer[step]` 두 글자를 이어 붙이고, 홀수이면 `answer[step]` 한 글자만 `result`에 담아 반환한다.

<br>

### 🖥 소스 코드

```py
def solution(s):
    answer = list(s)

    len_check = len(answer) % 2
    step = int(len(answer) / 2)

    if len_check == 0:
        result = answer[step-1]
        result += answer[step]
    else:
        result = answer[step]
    return result


print(solution("abcde"))
print(solution("qwer"))
```

<br>

### 💾 느낀점

문자열을 리스트로 변환해 인덱스로 접근하면 홀짝 분기가 직관적으로 정리됐다. 파이썬에서는 문자열 자체도 바로 인덱싱과 슬라이싱이 가능하므로 `list(s)` 없이 바로 잘라내는 쪽이 더 간결할 것 같다.
