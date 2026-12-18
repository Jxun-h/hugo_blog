---
author: ["Jxun-h"]
title: "[Programmers] 나누어 떨어지는 숫자 배열 with Python"
date: "2026-12-18 15:10:15+09:00"
description: ""
summary: ""
tags: ["PS", "정렬", "구현", "프로그래머스"]
categories: ["Algorithm"]
series: ["Programmers"]
ShowToc: false
---

<br>

## 📌 <a href="https://school.programmers.co.kr/learn/courses/30/lessons/12910" target="_blank">Programmers 12910 나누어 떨어지는 숫자 배열</a>

<br>

### 💡 조건

1.  자연수를 담은 길이 1 이상의 배열 `arr`에서 자연수 `divisor`로 나누어 떨어지는 원소만 모아 **오름차순으로 정렬**해 반환하는 문제다.

2.  `arr`의 원소는 서로 중복되지 않는다.

3.  나누어 떨어지는 원소가 하나도 없으면 `[-1]`을 반환한다.

4.  **정렬, 구현 유형의 문제**

<br>

### 🔖 예제 및 실행결과

| arr | divisor | return |
| --- | --- | --- |
| [5, 9, 7, 10] | 5 | [5, 10] |
| [2, 36, 1, 3] | 1 | [1, 2, 3, 36] |
| [3,2,6] | 10 | [-1] |

<br>

### ⌨️ 문제 풀이

1.  제너레이터 표현식 `list(x for x in arr if x % divisor == 0)`으로 `divisor`로 나누어 떨어지는 원소들을 걸러낸다.

2.  해당 리스트의 길이가 0보다 크면 `answer`에 필터링 결과를 담고, 비어 있으면 `answer = [-1]`을 대입한다.

    ```py
    if len(list(x for x in arr if x % divisor == 0)):
        answer = list(x for x in arr if x % divisor == 0)
    else:
        answer = [-1]
    ```

3.  마지막으로 `answer.sort()`로 오름차순 정렬한 뒤 반환한다.

<br>

### 🖥 소스 코드

```py
def solution(arr, divisor):

    if len(list(x for x in arr if x % divisor == 0)):
        answer = list(x for x in arr if x % divisor == 0)
    else:
        answer = [-1]

    answer.sort()

    return answer
```

<br>

### 💾 느낀점

조건에 맞는 원소를 한 줄 표현식으로 뽑아낸 뒤 정렬하면 되는 간단한 문제였다. 다만 같은 필터링 식을 조건문과 대입문에서 두 번 계산하고 있어서 변수에 한 번만 저장해 두고 비어 있는지 확인하는 편이 더 효율적일 것 같다.
