---
author: ["Jxun-h"]
title: "[Programmers] 최댓값과 최솟값 with Python"
date: "2026-12-18 15:30:05+09:00"
description: ""
summary: ""
tags: ["PS", "문자열", "구현", "프로그래머스"]
categories: ["Algorithm"]
series: ["Programmers"]
ShowToc: false
---

<br>

## 📌 <a href="https://school.programmers.co.kr/learn/courses/30/lessons/12939" target="_blank">Programmers 12939 최댓값과 최솟값</a>

<br>

### 💡 조건

1. 공백으로 구분된 둘 이상의 정수가 담긴 문자열 `s`가 주어진다.
2. 문자열에 포함된 숫자 중 최솟값과 최댓값을 찾아 `"(최소값) (최대값)"` 형태의 문자열로 반환해야 한다.
3. 음수 역시 정수로 포함될 수 있다.
4. **문자열 / 구현 유형의 문제**

<br>

### 🔖 예제 및 실행결과

| s | return |
| --- | --- |
| "1 2 3 4" | "1 4" |
| "-1 -2 -3 -4" | "-4 -1" |
| "-1 -1" | "-1 -1" |

<br>

### ⌨️ 문제 풀이

1. `s.split(' ')`으로 공백 기준 분리된 문자열 리스트 `x`를 만든다.
2. `x`의 각 원소 `k`를 `int(k)`로 정수 변환하여 리스트 `b`에 담는다.
3. `min(b)`와 `max(b)`를 각각 문자열로 변환해 공백으로 이어 붙여 `answer`에 저장한 뒤 반환한다.

<br>

### 🖥 소스 코드

```py
def solution(s):
    x = s.split(' ')
    answer = ''
    b = []
    for i in range(1):
        for k in x:
            b.append(int(k))
        answer = str(min(b))+" "
        answer += str(max(b))
    return answer
```

<br>

### 💾 느낀점

문자열 상태 그대로 비교하면 음수나 자릿수가 다른 수에서 사전순 비교가 일어나므로 반드시 정수로 변환한 뒤 최솟값과 최댓값을 구해야 했다.
`int`로 변환해 리스트에 담은 뒤 `min`과 `max`를 바로 적용하니 간단하게 풀렸다.
돌이켜 보면 바깥의 `for i in range(1):` 반복문은 불필요한 감싸기여서 다음에는 더 간결하게 정리하는 편이 좋겠다.
