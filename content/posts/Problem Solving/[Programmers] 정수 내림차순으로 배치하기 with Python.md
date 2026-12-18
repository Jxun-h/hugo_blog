---
author: ["Jxun-h"]
title: "[Programmers] 정수 내림차순으로 배치하기 with Python"
date: "2026-12-18 15:11:30+09:00"
description: ""
summary: ""
tags: ["PS", "정렬", "구현", "프로그래머스"]
categories: ["Algorithm"]
series: ["Programmers"]
ShowToc: false
---

<br>

## 📌 <a href="https://school.programmers.co.kr/learn/courses/30/lessons/12933" target="_blank">Programmers 12933 정수 내림차순으로 배치하기</a>

<br>

### 💡 조건

1.  1 이상 8,000,000,000 이하의 자연수 `n`의 각 자릿수를 **큰 것부터 작은 순으로 정렬**한 새로운 정수를 반환하는 문제다.

2.  예를 들어 `n = 118372`이면 `873211`을 반환한다.

3.  **정렬, 구현 유형의 문제**

<br>

### 🔖 예제 및 실행결과

| n | return |
| --- | --- |
| 118372 | 873211 |

<br>

### ⌨️ 문제 풀이

1.  `a = list(str(n))`으로 각 자릿수를 분리한 뒤, 정수로 변환해 리스트 `b`에 담는다.

2.  `b.sort()`로 오름차순 정렬한 뒤 `b.reverse()`로 뒤집어 내림차순으로 만든다.

    ```py
    b.sort()
    b.reverse()
    ```

3.  정렬된 `b`의 숫자를 문자열 `answer`에 차례로 이어 붙이고, 마지막에 `int(answer)`로 정수 변환해 반환한다.

<br>

### 🖥 소스 코드

```py
def solution(n):
    b = list()
    a = list(str(n))
    for x in range(len(a)):
        b.append(int(a[x]))

    b.sort()
    b.reverse()

    answer =""

    for x in range(len(b)):
        answer += str(b[x])

    return int(answer)
```

<br>

### 💾 느낀점

정수를 문자열과 숫자 리스트로 오가며 정렬하고 다시 정수로 합치는 흐름으로 풀었다. 사실 한 자리 숫자 문자는 문자열 상태 그대로 `sorted(str(n), reverse=True)`로 정렬해도 순서가 같아서 중간에 정수로 바꿀 필요는 없을 것 같다.
