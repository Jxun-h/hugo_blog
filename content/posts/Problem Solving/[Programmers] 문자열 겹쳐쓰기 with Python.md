---
author: ["Jxun-h"]
title: "[Programmers] 문자열 겹쳐쓰기 with Python"
date: "2026-12-18 15:00:55+09:00"
description: ""
summary: ""
tags: ["PS", "문자열", "구현", "프로그래머스"]
categories: ["Algorithm"]
series: ["Programmers"]
ShowToc: false
---

<br>

## 📌 <a href="https://school.programmers.co.kr/learn/courses/30/lessons/181943" target="_blank">Programmers 181943 문자열 겹쳐쓰기</a>

<br>

### 💡 조건

1.  문자열 `my_string`, `overwrite_string` 과 정수 `s` 가 주어진다.

2.  `my_string` 의 인덱스 `s` 부터 `overwrite_string` 의 길이만큼의 구간을 `overwrite_string` 으로 덮어쓴 문자열을 반환한다.

3.  제한사항은 다음과 같다.  
    `my_string` 과 `overwrite_string` 은 숫자와 알파벳으로 이루어져 있다.  
    `1 ≤ overwrite_string의 길이 ≤ my_string의 길이 ≤ 1,000`, `0 ≤ s ≤ my_string의 길이 - overwrite_string의 길이` 이다.

4.  **문자열, 구현 유형의 문제**

<br>

### 🔖 예제 및 실행결과

| my_string | overwrite_string | s | result |
| --- | --- | --- | --- |
| "He11oWor1d" | "lloWorl" | 2 | "HelloWorld" |
| "Program29b8UYP" | "merS123" | 7 | "ProgrammerS123" |

<br>

### ⌨️ 문제 풀이

1.  파이썬의 문자열은 불변(immutable) 객체이므로 인덱스로 문자를 바꾸기 위해 `my_string = list(my_string)` 으로 리스트로 변환한다.

2.  인덱스 `i` 를 `s` 부터 `len(overwrite_string) + s - 1` 까지 순회하면서 `my_string[i]` 를 `overwrite_string[i - s]` 로 교체한다.

    ```py
    my_string = list(my_string)
    for i in range(s, len(overwrite_string) + s):
        my_string[i] = overwrite_string[i - s]
    ```

3.  수정이 끝난 리스트를 `''.join(my_string)` 으로 다시 문자열로 합쳐 `answer` 에 저장한 뒤 반환한다.

<br>

### 🖥 소스 코드

```py
def solution(my_string, overwrite_string, s):
    my_string = list(my_string)
    for i in range(s, len(overwrite_string) + s):
        my_string[i] = overwrite_string[i - s]
    answer = ''.join(my_string)
    return answer
```

<br>

### 💾 느낀점

파이썬 문자열은 인덱스로 직접 수정할 수 없어 리스트로 바꾼 뒤 덮어쓰고 다시 `join` 하는 흐름으로 풀었다. 나중에 생각해 보니 문자열 슬라이싱을 써서 앞부분, 덮어쓸 부분, 뒷부분을 이어 붙이는 방식도 가능했을 것 같다.
