---
author: ["Jxun-h"]
title: "[Programmers] 문자열 내 마음대로 정렬하기 with Python"
date: "2026-12-18 15:10:25+09:00"
description: ""
summary: ""
tags: ["PS", "문자열", "정렬", "프로그래머스"]
categories: ["Algorithm"]
series: ["Programmers"]
ShowToc: false
---

<br>

## 📌 <a href="https://school.programmers.co.kr/learn/courses/30/lessons/12915" target="_blank">Programmers 12915 문자열 내 마음대로 정렬하기</a>

<br>

### 💡 조건

1.  소문자 알파벳 문자열들로 이루어진 배열 `strings`와 정수 `n`이 주어질 때, 각 문자열의 **인덱스 `n`번째 글자**를 기준으로 오름차순 정렬하는 문제다.

2.  인덱스 `n`번째 글자가 같은 문자열이 여러 개라면, **사전순**으로 앞선 문자열이 앞쪽에 위치해야 한다.

3.  `strings`는 길이 1 이상 50 이하이고, 각 문자열은 길이 1 이상 100 이하이며 항상 `n`보다 길다.

4.  **문자열, 정렬 유형의 문제**

<br>

### 🔖 예제 및 실행결과

| strings | n | return |
| --- | --- | --- |
| ["sun", "bed", "car"] | 1 | ["car", "bed", "sun"] |
| ["abce", "abcd", "cdx"] | 2 | ["abcd", "abce", "cdx"] |

<br>

### ⌨️ 문제 풀이

1.  정렬 기준을 별도의 키 함수로 넘기는 대신, 각 문자열의 맨 앞에 `n`번째 글자를 붙이는 방식을 사용한다.

    ```py
    for i in range(len(strings)):
        strings[i] = strings[i][n] + strings[i]
    ```

2.  `strings.sort()`를 호출하면 맨 앞 문자(`strings[i][n]`)로 먼저 비교되고, 같을 경우 뒤에 붙어 있는 원래 문자열 전체로 자연스럽게 사전순 비교가 이루어진다.

3.  정렬이 끝난 뒤 `for j in range(len(strings))`로 순회하며 앞에 붙였던 한 글자를 제외한 `strings[j][1:]`을 `answer`에 담아 반환한다.

<br>

### 🖥 소스 코드

```py
def solution(strings, n):
    answer = []
    for i in range(len(strings)):
        strings[i] = strings[i][n] + strings[i]

    strings.sort()

    for j in range(len(strings)):
        answer.append(strings[j][1:])
    return answer
```

<br>

### 💾 느낀점

기준 문자를 문자열 맨 앞에 붙였다가 정렬 후 떼어내는 아이디어 덕분에 동률일 때 사전순 정렬 조건까지 별도 처리 없이 해결됐다. `sorted(strings, key=lambda x: (x[n], x))`처럼 키 튜플로 푸는 방법도 함께 기억해 두면 좋겠다.
