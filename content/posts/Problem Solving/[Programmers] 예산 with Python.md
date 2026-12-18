---
author: ["Jxun-h"]
title: "[Programmers] 예산 with Python"
date: "2026-12-18 15:20:25+09:00"
description: ""
summary: ""
tags: ["PS", "그리디 알고리즘", "정렬", "프로그래머스"]
categories: ["Algorithm"]
series: ["Programmers"]
ShowToc: false
---

<br>

## 📌 <a href="https://school.programmers.co.kr/learn/courses/30/lessons/12982" target="_blank">Programmers 12982 예산</a>

<br>

### 💡 조건

1. 부서별 신청 금액 배열 `d`(길이 `1` 이상 `100` 이하, 각 원소는 `1` 이상 `100,000` 이하)와 전체 예산 `budget`(`1` 이상 `10,000,000` 이하)이 주어진다.
2. 지원할 때는 반드시 부서가 신청한 금액을 정확히 전액 지원해야 한다.
3. 예산 범위 내에서 물품을 지원할 수 있는 최대 부서 수를 반환한다.
4. **그리디 알고리즘, 정렬 유형의 문제**

<br>

### 🔖 예제 및 실행결과

| d | budget | result |
| --- | --- | --- |
| [1,3,2,5,4] | 9 | 3 |
| [2,2,3,3] | 10 | 4 |

<br>

### ⌨️ 문제 풀이

1. 신청 금액이 작은 부서부터 우선 지원해야 최대 개수를 채울 수 있으므로 `d.sort()`로 오름차순 정렬한다.
2. `for i in range(0, len(d))`로 순회하며 누적 금액 `sum`에 `d[i]`를 더한다.
3. `sum > budget`이 되면 더 이상 지원할 수 없으므로 `break`로 종료하고, 그 외에는 `answer += 1`로 지원 부서 수를 늘린 뒤 `answer`를 반환한다.

<br>

### 🖥 소스 코드

```py
def solution(d, budget):
    answer = 0
    sum = 0
    d.sort()
    for i in range (0, len(d)):
        sum += d[i]
        if sum > budget:
            break
        else:
            answer += 1
    return answer
```

<br>

### 💾 느낀점

최대한 많은 부서를 지원하려면 적은 금액부터 선택하는 그리디 전략이 최적이라는 점이 명확한 문제였다.
변수명으로 내장 함수 이름인 `sum`을 사용했는데, 이후 코드에서는 `total` 같은 이름으로 충돌을 피하는 습관을 들여야 할 것 같다.
