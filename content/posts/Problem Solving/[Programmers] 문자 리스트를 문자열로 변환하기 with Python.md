---
author: ["Jxun-h"]
title: "[Programmers] 문자 리스트를 문자열로 변환하기 with Python"
date: "2026-12-18 15:00:45+09:00"
description: ""
summary: ""
tags: ["PS", "문자열", "구현", "프로그래머스"]
categories: ["Algorithm"]
series: ["Programmers"]
ShowToc: false
---

<br>

## 📌 <a href="https://school.programmers.co.kr/learn/courses/30/lessons/181941" target="_blank">Programmers 181941 문자 리스트를 문자열로 변환하기</a>

<br>

### 💡 조건

1.  문자열 원소들이 담긴 배열 `arr` 가 주어진다.

2.  `arr` 의 원소들을 순서대로 이어 붙인 하나의 문자열을 반환한다.

3.  제한사항은 `1 ≤ arr의 길이 ≤ 200` 이며, 모든 원소는 알파벳 소문자 1글자로 이루어진 문자열이다.

4.  **문자열, 구현 유형의 문제**

<br>

### 🔖 예제 및 실행결과

| arr | result |
| --- | --- |
| ["a","b","c"] | "abc" |

<br>

### ⌨️ 문제 풀이

1.  빈 문자열 `''` 을 구분자로 하는 `join` 메서드를 호출해 `arr` 의 원소들을 모두 이어 붙인다.

    ```py
    answer = ''.join(arr)
    ```

2.  결합된 문자열 `answer` 를 반환한다.

<br>

### 🖥 소스 코드

```py
def solution(arr):
    answer = ''.join(arr)
    return answer
```

<br>

### 💾 느낀점

반복문으로 문자열에 `+` 연산을 누적하는 대신 `''.join(arr)` 을 쓰면 한 줄로 깔끔하게 처리할 수 있다. 문자열 리스트를 합칠 때는 습관처럼 `join` 을 쓰는 게 좋은 것 같다.
