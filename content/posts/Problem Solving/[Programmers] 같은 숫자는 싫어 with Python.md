---
author: ["Jxun-h"]
title: "[Programmers] 같은 숫자는 싫어 with Python"
date: "2026-12-18 15:10:10+09:00"
description: ""
summary: ""
tags: ["PS", "스택", "구현", "프로그래머스"]
categories: ["Algorithm"]
series: ["Programmers"]
ShowToc: false
---

<br>

## 📌 <a href="https://school.programmers.co.kr/learn/courses/30/lessons/12906" target="_blank">Programmers 12906 같은 숫자는 싫어</a>

<br>

### 💡 조건

1.  0부터 9까지의 정수로 이루어진 배열 `arr`에서 **연속적으로 나타나는 숫자**는 하나만 남기고 전부 제거하는 문제다.

2.  중복을 제거한 뒤 남은 원소들은 원래 `arr`의 순서를 유지해야 한다.

3.  배열 `arr`의 크기는 1,000,000 이하의 자연수이다.

4.  **스택, 구현 유형의 문제**

<br>

### 🔖 예제 및 실행결과

| arr | answer |
| --- | --- |
| [1,1,3,3,0,1,1] | [1,3,0,1] |
| [4,4,4,3,3] | [4,3] |

<br>

### ⌨️ 문제 풀이

1.  결과를 담을 리스트 `answer`와 직전 값을 기억할 변수 `pre = -1`을 준비한다.  
    원소 범위가 0~9이므로 `-1`은 배열의 어떤 값과도 겹치지 않는다.

2.  `arr`의 각 원소 `step`을 순서대로 보면서 `step != pre`일 때만 `answer.append(step)`을 수행하고 `pre = step`으로 갱신한다.

    ```py
    for step in arr:
        if step != pre:
            answer.append(step)
            pre = step
    ```

3.  연속된 같은 숫자는 건너뛰고 달라질 때만 기록하므로 $O(N)$ 한 번의 순회로 순서가 유지된 `answer`를 얻는다.

<br>

### 🖥 소스 코드

```py
def solution(arr):
    answer = list()
    pre = -1

    for step in arr:
        if step != pre:
            answer.append(step)
            pre = step

    return answer
```

<br>

### 💾 느낀점

전체 중복 제거가 아니라 연속된 중복만 제거해야 해서 직전 값 하나만 추적하면 해결되는 구조였다. `pre`를 입력 범위에 없는 `-1`로 초기화해 첫 번째 원소에 대한 별도 예외 처리 없이 깔끔하게 구현할 수 있었다.
