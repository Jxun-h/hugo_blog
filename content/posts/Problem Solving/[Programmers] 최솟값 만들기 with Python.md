---
author: ["Jxun-h"]
title: "[Programmers] 최솟값 만들기 with Python"
date: "2026-12-18 15:30:10+09:00"
description: ""
summary: ""
tags: ["PS", "그리디 알고리즘", "정렬", "프로그래머스"]
categories: ["Algorithm"]
series: ["Programmers"]
ShowToc: false
---

<br>

## 📌 <a href="https://school.programmers.co.kr/learn/courses/30/lessons/12941" target="_blank">Programmers 12941 최솟값 만들기</a>

<br>

### 💡 조건

1. 길이가 같은 두 자연수 배열 `A`, `B`(크기 및 각 원소 1,000 이하)가 주어진다.
2. 각 배열에서 아직 뽑지 않은 원소를 하나씩 골라 곱한 값을 배열 길이만큼 누적한다.
3. 최종 누적합이 최소가 되도록 만들었을 때의 최솟값을 반환해야 한다.
4. **그리디 알고리즘 / 정렬 유형의 문제**

<br>

### 🔖 예제 및 실행결과

| A | B | answer |
| --- | --- | --- |
| [1, 4, 2] | [5, 4, 4] | 29 |
| [1,2] | [3,4] | 10 |

<br>

### ⌨️ 문제 풀이

1. 두 배열 `a`, `b`를 모두 `sorted()`로 오름차순 정렬한다.
2. `b`의 마지막 원소부터 역순으로 가리키기 위해 인덱스 `c = len(b) - 1`을 둔다.
3. `a`의 가장 작은 원소 `x`부터 순회하며 `b[c]`(가장 큰 원소)와 곱해 `answer`에 누적하고 `c -= 1`로 줄여 나간다.
4. 모든 쌍의 곱을 누적한 `answer`를 반환한다.

<br>

### 🖥 소스 코드

```py
def solution(a,b):
    a = sorted(a)
    b = sorted(b)
    c = len(b)-1
    answer = 0
    for x in a:
        if c >= 0:
            answer += x*b[c]
            c-=1
    return answer
```

<br>

### 💾 느낀점

가장 작은 수와 가장 큰 수를 짝지어 곱해야 전체 합이 최소가 된다는 직관만 잡으면 바로 풀리는 그리디 문제였다.
두 배열을 모두 오름차순으로 정렬한 뒤 `b` 쪽만 뒤에서부터 인덱스로 접근해 곱을 누적했다.
`b`를 내림차순 정렬하고 `zip`으로 묶는 방식과도 같은 원리라 구현 자체가 깔끔했다.
