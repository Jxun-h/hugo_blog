---
author: ["Jxun-h"]
title: "[Programmers] 전화번호 목록 with Python"
date: "2026-12-18 15:30:55+09:00"
description: ""
summary: ""
tags: ["PS", "해시", "정렬", "프로그래머스"]
categories: ["Algorithm"]
series: ["Programmers"]
ShowToc: false
---

<br>

## 📌 <a href="https://school.programmers.co.kr/learn/courses/30/lessons/42577" target="_blank">Programmers 42577 전화번호 목록</a>

<br>

### 💡 조건

1. 전화번호 문자열 배열 `phone_book`(길이 1 이상 1,000,000 이하, 각 번호 길이 1~20)이 주어진다.
2. 같은 전화번호는 중복해서 들어있지 않다.
3. 어떤 번호가 다른 번호의 접두어인 경우가 하나라도 있으면 `false`, 없으면 `true`를 반환해야 한다.
4. **해시 / 정렬 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 실행결과 예시

| phone_book | return |
| --- | --- |
| ["119", "97674223", "1195524421"] | false |
| ["123","456","789"] | true |
| ["12","123","1235","567","88"] | false |

<br>

### ⌨️ 문제 풀이

1. `phoneBook.sort()`로 전화번호 배열을 사전순으로 정렬한다.
2. 사전순 정렬 상태에서는 어떤 번호가 다른 번호의 접두어라면 반드시 인접한 쌍으로 위치하게 된다.
3. `zip(phoneBook, phoneBook[1:])`으로 인접한 두 번호 `p1`, `p2`를 순회하며 `p2.startswith(p1)`이 참이면 즉시 `False`를 반환한다.
4. 끝까지 접두어 관계가 발견되지 않으면 `True`를 반환한다.

<br>

### 🖥 소스 코드

```py
def solution(phoneBook):
    phoneBook.sort()

    for p1, p2 in zip(phoneBook, phoneBook[1:]):
        if p2.startswith(p1):
            return False
    return True
```

<br>

### 💾 느낀점

해시 카테고리의 문제였지만, 문자열을 사전순으로 정렬하면 접두어 관계에 있는 번호들이 바로 옆에 붙는다는 성질을 이용하면 훨씬 간결하게 풀 수 있었다.
`zip`과 `startswith`를 조합해 인접한 쌍만 한 번씩 확인하니 최대 100만 개 입력에서도 효율성 테스트를 깔끔하게 통과했다.
문제 분류에만 얽매이지 않고 정렬의 성질을 떠올린 점이 좋았다.
