---
author: ["Jxun-h"]
title: "[Programmers] 불량 사용자 with Python"
date: "2026-12-18 15:40:50+09:00"
description: ""
summary: ""
tags: ["PS", "완전탐색", "문자열", "프로그래머스"]
categories: ["Algorithm"]
series: ["Programmers"]
ShowToc: false
---

<br>

## 📌 <a href="https://school.programmers.co.kr/learn/courses/30/lessons/64064" target="_blank">Programmers 64064 불량 사용자</a>

<br>

### 💡 조건

1. 응모자 아이디 목록 `user_id`와 일부 문자가 `'*'`로 가려진 불량 사용자 패턴 목록 `banned_id`가 주어진다(`1 <= len <= 8`, 각 아이디 길이 `1` 이상 `8` 이하).
2. 각 `banned_id`는 서로 다른 `user_id` 하나에 매핑되어야 하며, 같은 `user_id`가 중복 선택될 수 없다.
3. 제재 아이디 목록은 나열 순서와 무관하게 구성원이 동일하면 같은 경우로 취급할 때, 가능한 제재 아이디 목록의 경우의 수를 반환한다.
4. **완전탐색 및 문자열 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 실행결과 예시

| 제재 아이디 |
| --- |
| fradi |
| frodo |
| abc123 |
| frodoc |

<br>

### ⌨️ 문제 풀이

1. `check(ban, usr)` 함수는 두 리스트의 같은 위치 문자열끼리 길이가 같은지 확인하고, 각 문자 위치에서 `ban[i][j] == '*'`이면 건너뛰며 그 외 문자가 일치하지 않으면 `False`를 반환한다.
2. `user_id`의 크기가 최대 `8`이므로 `itertools.permutations(user_id, len(banned_id))`로 `banned_id` 길이만큼 뽑은 모든 순열 `usr`을 생성한다.
3. `check(banned_id, usr)`가 참이면 순서를 무시하고 중복을 제거하기 위해 `usr = set(usr)`로 변환한 뒤 `answer`에 없을 때만 추가하고, 최종적으로 `len(answer)`를 반환한다.

```python
for usr in list(permutations(user_id, len(banned_id))):
    if check(banned_id, usr):
        usr = set(usr)
        if usr not in answer:
            answer.append(usr)
```

<br>

### 🖥 소스 코드

```py
from itertools import permutations


def check(ban, usr):
    for i in range(len(usr)):
        if len(ban[i]) != len(usr[i]):
            return False

        for j in range(len(usr[i])):
            if ban[i][j] == '*':
                continue

            if ban[i][j] != usr[i][j]:
                return False

    return True


def solution(user_id, banned_id):
    answer = []

    for usr in list(permutations(user_id, len(banned_id))):
        if check(banned_id, usr):
            usr = set(usr)
            if usr not in answer:
                answer.append(usr)

    return len(answer)
```

<br>

### 💾 느낀점

입력 크기 제한이 `8` 이하로 매우 작아서 순열을 이용한 완전탐색으로 충분히 해결할 수 있었다. 순서가 달라도 같은 조합을 하나로 세야 하는 조건을 `set` 변환과 중복 체크로 간단히 처리할 수 있었다.
