---
author: ["Jxun-h"]
title: "[Programmers] 행렬의 덧셈 with Python"
date: "2026-12-18 15:20:10+09:00"
description: ""
summary: ""
tags: ["PS", "구현", "수학", "프로그래머스"]
categories: ["Algorithm"]
series: ["Programmers"]
ShowToc: false
---

<br>

## 📌 <a href="https://school.programmers.co.kr/learn/courses/30/lessons/12950" target="_blank">Programmers 12950 행렬의 덧셈</a>

<br>

### 💡 조건

1. 행과 열의 크기가 같은 두 2차원 행렬 `arr1`, `arr2`가 주어진다.
2. 각 행렬의 행과 열의 길이는 `500`을 넘지 않는다.
3. 같은 행, 같은 열 위치의 원소를 서로 더한 결과 행렬을 반환한다.
4. **구현, 수학 유형의 문제**

<br>

### 🔖 예제 및 실행결과

| arr1 | arr2 | return |
| --- | --- | --- |
| [[1,2],[2,3]] | [[3,4],[5,6]] | [[4,6],[7,9]] |
| [[1],[2]] | [[3],[4]] | [[4],[6]] |

<br>

### ⌨️ 문제 풀이

1. `numpy`를 불러온 뒤 `arr1`, `arr2`를 각각 `np.array(arr1)`, `np.array(arr2)`로 변환해 `a`, `b`에 저장한다.
2. NumPy 배열의 원소별 덧셈 연산 `answer = a + b`로 두 행렬의 합을 계산한다.
3. 반환 형식을 파이썬 리스트로 맞추기 위해 `answer.tolist()`를 반환한다.

<br>

### 🖥 소스 코드

```py
import numpy as np

def solution(arr1, arr2):
    a, b = np.array(arr1), np.array(arr2)
    answer = a+b
    return answer.tolist()
```

<br>

### 💾 느낀점

프로그래머스 파이썬 환경에서 `numpy`를 사용할 수 있어 `a + b` 한 줄로 행렬 덧셈을 깔끔하게 처리했다.
표준 라이브러리만 사용해야 하는 환경이라면 `zip`을 중첩한 리스트 컴프리헨션으로 동일하게 구현하는 연습도 병행해 두어야 할 것 같다.
