---
author: ["Jxun-h"]
title: "[Programmers] 문자열 내림차순으로 배치하기 with Python"
date: "2026-12-18 15:10:35+09:00"
description: ""
summary: ""
tags: ["PS", "문자열", "정렬", "프로그래머스"]
categories: ["Algorithm"]
series: ["Programmers"]
ShowToc: false
---

<br>

## 📌 <a href="https://school.programmers.co.kr/learn/courses/30/lessons/12917" target="_blank">Programmers 12917 문자열 내림차순으로 배치하기</a>

<br>

### 💡 조건

1.  영문 대소문자로만 구성된 길이 1 이상의 문자열 `s`의 문자들을 큰 것부터 작은 순으로 정렬해 새로운 문자열을 반환하는 문제다.

2.  **대문자는 소문자보다 작은 것**으로 간주한다.

3.  **문자열, 정렬 유형의 문제**

<br>

### 🔖 예제 및 실행결과

| s | return |
| --- | --- |
| "Zbcdefg" | "gfedcbZ" |

<br>

### ⌨️ 문제 풀이

1.  문자열 `s`를 `a = list(s)`로 문자 리스트로 변환한다.

2.  `a.sort(reverse=True)`로 내림차순 정렬한다.  
    아스키 코드상 소문자(`'a'`~`'z'`, 97~122)가 대문자(`'A'`~`'Z'`, 65~90)보다 크므로, 역순 정렬만으로 문제 조건에 맞게 배치된다.

    ```py
    a = list(s)
    a.sort(reverse=True)
    answer = ""
    for x in a:
        answer += x
    ```

3.  정렬된 리스트 `a`의 문자들을 `answer`에 차례로 이어 붙여 반환한다.

<br>

### 🖥 소스 코드

```py
def solution(s):

    a = list(s)
    a.sort(reverse=True)
    answer = ""
    for x in a:
        answer += x
    return answer


print(solution("Zbcdefg"))
```

<br>

### 💾 느낀점

아스키 코드 순서가 문제에서 요구하는 대소문자 크기 규칙과 정확히 일치해서 기본 내림차순 정렬만으로 해결됐다. 문자들을 합칠 때는 반복문 대신 `"".join(a)`를 쓰면 더 파이썬답게 작성할 수 있을 것 같다.
