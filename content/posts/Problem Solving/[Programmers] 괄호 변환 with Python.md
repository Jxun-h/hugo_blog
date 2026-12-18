---
author: ["Jxun-h"]
title: "[Programmers] 괄호 변환 with Python"
date: "2026-12-18 15:32:10+09:00"
description: ""
summary: ""
tags: ["PS", "구현", "재귀", "프로그래머스"]
categories: ["Algorithm"]
series: ["Programmers"]
ShowToc: false
---

<br>

## 📌 <a href="https://school.programmers.co.kr/learn/courses/30/lessons/60058" target="_blank">Programmers 60058 괄호 변환</a>

<br>

### 💡 조건

1. `'('`와 `')'`의 개수가 같은 균형잡힌 괄호 문자열 `p`(길이 2 이상 1,000 이하 짝수)가 주어진다.
2. `p`를 더 이상 분리할 수 없는 균형잡힌 문자열 `u`와 나머지 `v`로 나눈 뒤, `u`가 올바른 괄호 문자열이면 `u + 변환(v)`를 반환한다.
3. `u`가 올바른 괄호 문자열이 아니면 `'(' + 변환(v) + ')'` 뒤에 `u`의 양 끝 문자를 제거하고 나머지 괄호 방향을 뒤집은 문자열을 붙여 반환한다.
4. 빈 문자열이면 빈 문자열을 반환하며, 최종 변환된 올바른 괄호 문자열을 구해야 한다.
5. **구현 / 재귀 유형의 문제**

<br>

### 🔖 예제 및 실행결과

| p | result |
| --- | --- |
| "(()())()" | "(()())()" |
| ")(" | "()" |
| "()))((()" | "()(())()" |

<br>

### ⌨️ 문제 풀이

1. `get_idx(s)`는 문자열을 앞에서부터 보며 `'('`이면 `cnt += 1`, `')'`이면 `cnt -= 1`을 수행해 처음으로 `cnt == 0`이 되는 인덱스 `i`를 반환한다.
2. `check_u(s)`는 `'('` 개수를 세면서 `')'`를 만났을 때 `cnt == 0`이면 즉시 `False`를 반환하여 올바른 괄호 문자열인지 판별한다.
3. `solution(p)`는 `p == ''`이면 빈 문자열을 반환하고, 아니면 `get_idx(p)` 결과로 `u, v = p[:i + 1], p[i + 1:]`를 분리한다.
4. `check_u(u)`가 참이면 `u + solution(v)`를 반환하고, 거짓이면 `'(' + solution(v) + ')'`를 만든 뒤 `u[1:-1]`을 리스트로 바꿔 각 괄호 방향을 반전해 이어 붙여 반환한다.

<br>

### 🖥 소스 코드

```py
def get_idx(s):
    cnt = 0
    for i in range(len(s)):
        if s[i] == '(':
            cnt += 1
        else:
            cnt -= 1
            
        if cnt == 0:
            return i

    return cnt


def check_u(s):
    cnt = 0
    for i in s:
        if i == '(':
            cnt += 1

        else:
            if cnt == 0:
                return False
            cnt -= 1

    return True



def solution(p):
    answer = ''
    if p == '':
        return answer

    i = get_idx(p)
    u, v = p[:i + 1], p[i + 1:]

    if check_u(u):
        answer = u + solution(v)

    else:
        print("u >> ", u, "v >> ", v)
        answer = '('
        answer += solution(v)
        answer += ')'

        u = list(u[1:-1])
        for i in range(len(u)):
            if u[i] == '(':
                u[i] = ')'
            else:
                u[i] = '('

        answer += ''.join(u)

    return answer



print(solution(")("))
```

<br>

### 💾 느낀점

문제에서 알고리즘 절차를 1~4단계로 정확하게 제시해 주었기 때문에, 분리 위치 탐색(`get_idx`), 올바른 괄호 판별(`check_u`), 재귀 변환(`solution`)으로 역할을 나누어 그대로 구현했다.
4-4 단계에서 문자열을 뒤집는 것(`reverse`)이 아니라 각 괄호의 방향을 반전해야 한다는 점을 주의해서 처리했다.
제출 코드에 디버깅용 `print` 문이 남아 있는 점은 다음 제출 때 미리 정리하는 습관을 들여야겠다.
