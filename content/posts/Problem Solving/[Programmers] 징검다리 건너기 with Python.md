---
author: ["Jxun-h"]
title: "[Programmers] 징검다리 건너기 with Python"
date: "2026-12-18 15:40:45+09:00"
description: ""
summary: ""
tags: ["PS", "이분 탐색", "프로그래머스"]
categories: ["Algorithm"]
series: ["Programmers"]
ShowToc: false
---

<br>

## 📌 <a href="https://school.programmers.co.kr/learn/courses/30/lessons/64062" target="_blank">Programmers 64062 징검다리 건너기</a>

<br>

### 💡 조건

1. 디딤돌의 내구도 배열 `stones`(`1 <= len <= 200,000`, 각 원소 `1` 이상 `200,000,000` 이하)와 한 번에 건너뛸 수 있는 최대 칸 수 `k`(`1 <= k <= len(stones)`)가 주어진다.
2. 한 명이 건널 때마다 밟은 디딤돌의 숫자가 `1`씩 줄어들며, `0`이 된 디딤돌은 밟을 수 없어 가장 가까운 다음 디딤돌로 건너뛴다.
3. 정확성과 효율성 테스트를 모두 통과하도록 최대 몇 명까지 징검다리를 건널 수 있는지 구해 반환한다.
4. **이분 탐색(파라메트릭 서치) 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 실행결과 예시

| stones | k | result |
| --- | --- | --- |
| [2, 4, 5, 3, 2, 1, 4, 2, 5, 1] | 3 | 3 |

<br>

### ⌨️ 문제 풀이

1. 건널 수 있는 인원수의 범위를 `left, right = 1, 200000000`으로 설정하고 `while left <= right`로 이분 탐색을 수행한다.
2. 중간값 `mid = (left + right) // 2`명이 건넌다고 가정할 때, `stones`를 순회하며 `i - mid < 1`(즉 `mid` 이하인 디딤돌)이 연속으로 몇 개 나오는지 `cnt`로 센다. 그렇지 않으면 `cnt = 0`으로 초기화하고, `cnt >= k`가 되면 즉시 반복을 중단한다.
3. `cnt >= k`이면 연속 `k`개 이상의 디딤돌이 `0` 이하가 되어 더 이상 건널 수 없으므로 `right = mid - 1`로 줄이고, 아니면 `left = mid + 1`로 늘린다.
4. 반복이 끝났을 때 `left`가 조건을 만족하는 최대 인원수가 되어 반환한다.

```python
for i in stones:
    if i - mid < 1:
        cnt += 1
    else:
        cnt = 0
    if cnt >= k:
        break
```

<br>

### 🖥 소스 코드

```py
def solution(stones, k):
    left, right = 1, 200000000

    while left <= right:
        mid = (left + right) // 2
        cnt = 0
        for i in stones:
            if i - mid < 1:
                cnt += 1
            else:
                cnt = 0

            if cnt >= k:
                break

        if cnt >= k:
            right = mid - 1

        else:
            left = mid + 1

    return left


# 3
print(solution([2, 4, 5, 3, 2, 1, 4, 2, 5, 1], 3))
```

<br>

### 💾 느낀점

한 명씩 직접 시뮬레이션하면 `stones`의 값 범위(`200,000,000`) 때문에 효율성 테스트를 통과할 수 없어 이분 탐색으로 접근했다. "`mid`명이 건넌 후 연속으로 `0` 이하가 되는 디딤돌이 `k`개 이상인가"라는 결정 문제로 바꾸니 $O(N \log M)$에 깔끔하게 풀렸다.
