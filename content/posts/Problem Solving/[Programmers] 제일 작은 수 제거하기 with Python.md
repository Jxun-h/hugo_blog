---
author: ["Jxun-h"]
title: "[Programmers] 제일 작은 수 제거하기 with Python"
date: "2026-12-18 15:11:40+09:00"
description: ""
summary: ""
tags: ["PS", "구현", "프로그래머스"]
categories: ["Algorithm"]
series: ["Programmers"]
ShowToc: false
---

<br>

## 📌 <a href="https://school.programmers.co.kr/learn/courses/30/lessons/12935" target="_blank">Programmers 12935 제일 작은 수 제거하기</a>

<br>

### 💡 조건

1.  정수가 저장된 길이 1 이상의 배열 `arr`에서 **가장 작은 수**를 제거한 배열을 반환하는 문제다.

2.  `arr`의 원소는 서로 중복되지 않으며, 제거 후 빈 배열이 되면 `[-1]`을 반환한다.

3.  **구현 유형의 문제**

<br>

### 🔖 예제 및 실행결과

| arr | return |
| --- | --- |
| [4,3,2,1] | [4,3,2] |
| [10] | [-1] |

<br>

### ⌨️ 문제 풀이

1.  `min(arr)`로 최솟값을 찾고, `arr.remove(min(arr))`로 해당 원소를 배열에서 제거한다.  
    원소가 모두 서로 다르므로 최솟값은 유일하게 한 번만 등장한다.

2.  제거 후 배열의 길이가 0보다 크면 `arr`을, 비어 있으면 `[-1]`을 조건부 표현식으로 반환한다.

    ```py
    arr.remove(min(arr))
    return arr if len(arr) > 0 else [-1]
    ```

<br>

### 🖥 소스 코드

```py
def solution(arr):
    arr.remove(min(arr))
    return arr if len(arr) > 0 else [-1]
```

<br>

### 💾 느낀점

중복 원소가 없다는 조건 덕분에 `remove(min(arr))` 한 번으로 원하는 원소만 정확히 지울 수 있었다. 최솟값을 찾고 제거하는 과정이 모두 선형 탐색이지만 코드가 간결하고 직관적으로 정리됐다.
