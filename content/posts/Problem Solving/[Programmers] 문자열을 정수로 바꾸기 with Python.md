---
author: ["Jxun-h"]
title: "[Programmers] 문자열을 정수로 바꾸기 with Python"
date: "2026-12-18 15:11:00+09:00"
description: ""
summary: ""
tags: ["PS", "문자열", "구현", "프로그래머스"]
categories: ["Algorithm"]
series: ["Programmers"]
ShowToc: false
---

<br>

## 📌 <a href="https://school.programmers.co.kr/learn/courses/30/lessons/12925" target="_blank">Programmers 12925 문자열을 정수로 바꾸기</a>

<br>

### 💡 조건

1.  부호(`+`, `-`)와 숫자로 이루어진 문자열 `s`를 정수로 변환해 반환하는 문제다.

2.  `s`의 길이는 1 이상 5 이하이며, `"0"`으로 시작하지 않고 잘못된 값은 입력되지 않는다.

3.  **문자열, 구현 유형의 문제**

<br>

### 🔖 예제 및 실행결과

| s | return |
| --- | --- |
| "1234" | 1234 |
| "-1234" | -1234 |

<br>

### ⌨️ 문제 풀이

1.  파이썬 내장 함수 `int()`는 문자열 맨 앞의 `+`, `-` 부호까지 자동으로 인식해 정수로 변환한다.

    ```py
    def solution(s):
        return int(s)
    ```

2.  따라서 `int(s)`를 그대로 반환하면 모든 조건을 만족한다.

<br>

### 🖥 소스 코드

```py
def solution(s):
    return int(s)


print(solution('-1234'))
```

<br>

### 💾 느낀점

파이썬의 `int()`가 양수와 음수 부호 문자열을 모두 처리해 주어서 한 줄로 해결했다. 언어 내장 기능에 익숙해지면 이런 기본 변환 문제는 부담 없이 처리할 수 있는 것 같다.
