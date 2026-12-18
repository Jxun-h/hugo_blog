---
author: ["Jxun-h"]
title: "[Programmers] 실패율 with Python"
date: "2026-12-18 15:21:00+09:00"
description: ""
summary: ""
tags: ["PS", "구현", "정렬", "프로그래머스"]
categories: ["Algorithm"]
series: ["Programmers"]
ShowToc: false
---

<br>

## 📌 <a href="https://school.programmers.co.kr/learn/courses/30/lessons/42889" target="_blank">Programmers 42889 실패율</a>

<br>

### 💡 조건

1. 전체 스테이지 개수 `N`(`1` 이상 `500` 이하)과 사용자가 현재 멈춰 있는 스테이지 번호 배열 `stages`(길이 `1` 이상 `200,000` 이하, 값은 `1` 이상 `N + 1` 이하)가 주어진다.
2. 실패율은 `스테이지에 도달했으나 클리어하지 못한 플레이어 수 / 스테이지에 도달한 플레이어 수`로 정의하며, 도달한 유저가 없으면 실패율은 `0`이다.
3. 실패율이 높은 스테이지부터 내림차순으로, 실패율이 같으면 작은 스테이지 번호가 먼저 오도록 정렬한 배열을 반환한다.
4. **구현, 정렬 유형의 문제**

<br>

### 🔖 예제 및 실행결과

| N | stages | result |
| --- | --- | --- |
| 5 | [2, 1, 2, 6, 2, 4, 3, 3] | [3,4,2,1,5] |
| 4 | [4,4,4,4,4] | [4,1,2,3] |

<br>

### ⌨️ 문제 풀이

1. 전체 도달 인원 `total = len(stages)`로 초기화하고 `1`번부터 `N`번 스테이지까지 순회한다.
2. 현재 `stage`에 멈춰 있는 유저 수 `cnt = stages.count(stage)`를 구하고, `cnt == 0 and total == 0`이면 `fail_per = 0`, 아니면 `fail_per = cnt / total`로 실패율을 계산해 `(fail_per, stage)` 튜플을 `result`에 추가한다.
3. 다음 스테이지로 넘어가기 전에 `total -= cnt`로 현재 스테이지에 막힌 인원을 제외한다.
4. `result.sort(key=lambda x: (-x[0], x[1]))`로 실패율 내림차순, 스테이지 번호 오름차순 정렬한 뒤 스테이지 번호만 추출해 반환한다.

<br>

### 🖥 소스 코드

```py
def solution(N, stages):
    result = []
    total = len(stages)
    for stage in range(1, N + 1):
        cnt = stages.count(stage)
        if cnt == 0 and total == 0:
            fail_per = 0
        else:
            fail_per = cnt / total

        result.append((fail_per, stage))

        total -= cnt
    result.sort(key=lambda x: (-x[0], x[1]))

    answer = [i[1] for i in result]

    return answer
```

<br>

### 💾 느낀점

스테이지 번호를 1부터 차례대로 올라가며 `total`에서 현재 스테이지 인원 `cnt`를 빼는 방식으로 도달 인원을 관리했다.
도달한 유저가 없어 `total == 0`일 때의 0 나눗셈 예외와 다중 정렬 키 `(-x[0], x[1])`를 정확히 처리하는 것이 핵심이었다.
