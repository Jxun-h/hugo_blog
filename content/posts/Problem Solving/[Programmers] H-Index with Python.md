---
author: ["Jxun-h"]
title: "[Programmers] H-Index with Python"
date: "2026-12-18 15:31:10+09:00"
description: ""
summary: ""
tags: ["PS", "정렬", "완전탐색", "프로그래머스"]
categories: ["Algorithm"]
series: ["Programmers"]
ShowToc: false
---

<br>

## 📌 <a href="https://school.programmers.co.kr/learn/courses/30/lessons/42747" target="_blank">Programmers 42747 H-Index</a>

<br>

### 💡 조건

1. 발표한 논문의 인용 횟수 배열 `citations`(길이 1~1,000, 인용 횟수 0~10,000)가 주어진다.
2. 발표한 `n`편 중 `h`번 이상 인용된 논문이 `h`편 이상이고 나머지 논문이 `h`번 이하 인용되었을 때, 가능한 `h`의 최댓값을 구해야 한다.
3. **정렬 / 완전탐색 유형의 문제**

<br>

### 🔖 예제 및 실행결과

| citations | return |
| --- | --- |
| [3, 0, 6, 1, 5] | 3 |

<br>

### ⌨️ 문제 풀이

1. 논문 수 `n = len(citations)`을 구하고, 가능한 `h`의 범위인 `0`부터 `n`까지 반복한다.
2. 각 `h`에 대해 `citations`를 순회하며 `h <= step`을 만족하는 논문 수 `cnt`를 센다.
3. `cnt != 0 and h <= cnt`를 만족하면 `h_index`를 현재 `h`로 갱신한다.
4. `h`가 오름차순으로 커지므로 반복이 끝났을 때 저장된 최댓값 `h_index`를 반환한다.

<br>

### 🖥 소스 코드

```py
def solution(citations):
    n = len(citations)
    h_index = 0

    for h in range(n+1):
        cnt = 0
        for step in citations:
            if h <= step:
                cnt += 1

        if cnt != 0 and h <= cnt:
            h_index = h

    return h_index
```

<br>

### 💾 느낀점

H-Index의 값이 전체 논문 수 `n`을 넘을 수 없다는 점에 주목해 `0`부터 `n`까지 직접 후보 `h`를 검사했다.
`n`이 최대 1,000이라 `O(n^2)` 완전탐색으로도 충분히 빠르게 동작하며, H-Index 정의를 그대로 코드로 옮겨 헷갈릴 여지가 적었다.
내림차순 정렬 후 인덱스와 비교하면 `O(n log n)`으로도 줄일 수 있다는 점을 함께 기억해 두면 좋겠다.
