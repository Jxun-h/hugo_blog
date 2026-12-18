---
author: ["Jxun-h"]
title: "[Programmers] 평균 구하기 with Python"
date: "2026-12-18 15:12:00+09:00"
description: ""
summary: ""
tags: ["PS", "수학", "구현", "프로그래머스"]
categories: ["Algorithm"]
series: ["Programmers"]
ShowToc: false
---

<br>

## 📌 <a href="https://school.programmers.co.kr/learn/courses/30/lessons/12944" target="_blank">Programmers 12944 평균 구하기</a>

<br>

### 💡 조건

1.  정수를 담은 배열 `arr`의 **평균값**을 반환하는 문제다.

2.  `arr`의 길이는 1 이상 100 이하이며, 각 원소는 $-10,000$ 이상 $10,000$ 이하의 정수이다.

3.  **수학, 구현 유형의 문제**

<br>

### 🔖 예제 및 실행결과

| arr | return |
| --- | --- |
| [1,2,3,4] | 2.5 |
| [5,5] | 5 |

<br>

### ⌨️ 문제 풀이

1.  파이썬 내장 함수 `sum(arr)`로 배열 원소의 총합을 구하고 `len(arr)`로 원소 개수를 구한다.

    ```py
    def solution(arr):
        return sum(arr) / len(arr)
    ```

2.  실수 나눗셈 `/`로 평균값을 계산해 바로 반환한다.

<br>

### 🖥 소스 코드

```py
def solution(arr):
    return sum(arr) / len(arr)

print(solution([1, 2, 3, 4]))
print(solution([5, 5]))
```

<br>

### 💾 느낀점

내장 함수 `sum()`과 `len()`만으로 평균을 한 줄에 계산할 수 있었다. 배열 길이가 1 이상으로 보장되어 있어 0으로 나누는 예외 상황도 걱정할 필요가 없었다.
