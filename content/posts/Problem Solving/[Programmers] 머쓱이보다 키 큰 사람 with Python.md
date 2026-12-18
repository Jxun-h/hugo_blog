---
author: ["Jxun-h"]
title: "[Programmers] 머쓱이보다 키 큰 사람 with Python"
date: "2026-12-18 15:00:00+09:00"
description: ""
summary: ""
tags: ["PS", "구현", "배열", "프로그래머스"]
categories: ["Algorithm"]
series: ["Programmers"]
ShowToc: false
---

<br>

## 📌 <a href="https://school.programmers.co.kr/learn/courses/30/lessons/120585" target="_blank">Programmers 120585 머쓱이보다 키 큰 사람</a>

<br>

### 💡 조건

1.  반 친구들의 키가 담긴 정수 배열 `array` 와 머쓱이의 키 `height` 가 매개변수로 주어진다.

2.  `array` 의 원소 중 `height` 보다 **키가 큰 사람(초과)**의 수를 구해 반환한다.

3.  제한사항은 `1 ≤ array의 길이 ≤ 100`, `1 ≤ height ≤ 200`, `1 ≤ array의 원소 ≤ 200` 이다.

4.  **구현, 배열 유형의 문제**

<br>

### 🔖 예제 및 실행결과

| array | height | result |
| --- | --- | --- |
| [149, 180, 192, 170] | 167 | 3 |
| [180, 120, 140] | 190 | 0 |

<br>

### ⌨️ 문제 풀이

1.  머쓱이보다 키가 큰 사람 수를 셀 변수 `answer` 를 0으로 초기화한다.

2.  `for i in array:` 로 배열의 원소를 하나씩 순회하면서 `i > height` 인지 확인한다.  
    키가 같은 경우는 포함하지 않으므로 `>=` 가 아니라 `>` 로 비교한다.

    ```py
    for i in array:
        if i > height:
            answer += 1
    ```

3.  조건을 만족할 때마다 `answer` 를 1씩 증가시킨 뒤, 순회가 끝나면 `answer` 를 반환한다.

<br>

### 🖥 소스 코드

```py
def solution(array, height):
    answer = 0
    for i in array:
        if i > height:
            answer += 1
    return answer
```

<br>

### 💾 느낀점

배열을 처음부터 끝까지 한 번 훑으면서 조건에 맞는 원소 개수만 세면 되는 간단한 구현 문제였다. 키가 같은 경우는 제외해야 하므로 비교 연산자를 초과(`>`)로 두는 점만 신경 쓰면 충분하다. 리스트 컴프리헨션이나 `sum` 으로 줄일 수도 있지만 기본 반복문 형태가 가장 직관적인 것 같다.
