---
author: ["Jxun-h"]
title: "[Programmers] 튜플 with Python"
date: "2026-12-18 15:32:15+09:00"
description: ""
summary: ""
tags: ["PS", "문자열", "정렬", "프로그래머스"]
categories: ["Algorithm"]
series: ["Programmers"]
ShowToc: false
---

<br>

## 📌 <a href="https://school.programmers.co.kr/learn/courses/30/lessons/64065" target="_blank">Programmers 64065 튜플</a>

<br>

### 💡 조건

1. 중복 없는 튜플 `(a1, a2, ..., an)`을 부분 집합들의 나열로 표현한 문자열 `s`(길이 5 이상 1,000,000 이하)가 주어진다.
2. 각 집합 내부 원소 순서와 집합들의 나열 순서는 뒤섞여 있을 수 있다.
3. 문자열 `s`가 표현하는 원래 튜플을 정수 배열로 복원해 반환해야 한다.
4. **문자열 / 정렬 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 실행결과 예시

| s | result |
| --- | --- |
| "{{2},{2,1},{2,1,3},{2,1,3,4}}" | [2, 1, 3, 4] |
| "{{1,2,3},{2,1},{1,2,4,3},{2}}" | [2, 1, 3, 4] |
| "{{20,111},{111}}" | [111, 20] |
| "{{123}}" | [123] |
| "{{4,2,3},{3},{2,3,4,1},{2,3}}" | [3, 2, 4, 1] |

<br>

### ⌨️ 문제 풀이

1. `sep_tuple(s)`에서 `s.replace('{{', '{').replace('}}', '}')`로 바깥 중괄호 한 겹을 제거한 문자열 `txt`를 만든다.
2. `txt`를 한 글자씩 순회하며 숫자 문자는 `num`에 이어 붙이고, 집합 내부 쉼표(`txt[k] == ',' and txt[k + 1] != '{'`)나 닫는 중괄호 `}`를 만나면 `int(num)`을 현재 집합 리스트 `tmp`에 추가한다.
3. `}`를 만날 때마다 완성된 집합 `tmp`를 `res`에 담고 `tmp`를 초기화한다.
4. `res`를 원소 개수 오름차순(`key=lambda x: len(x)`)으로 정렬한 뒤, 각 집합을 순회하며 `ans`에 아직 없는 원소 `j`만 순서대로 추가해 반환한다.

<br>

### 🖥 소스 코드

```py
def sep_tuple(s):
    txt = s.replace('{{', '{').replace('}}', '}')
    res = []
    tmp = []
    num = ''

    ans = []

    for k in range(len(txt)):
        if txt[k] == '{':
            num = ''

        if txt[k].isnumeric():
            num += txt[k]

        if txt[k] == ',' and txt[k + 1] != '{':
            tmp.append(int(num))
            num = ''

        if txt[k] == '}':
            if num != '':
                tmp.append(int(num))

            res.append(tmp)
            tmp = []

    res.sort(key=lambda x: len(x))
    for r in res:
        for j in r:
            if j not in ans:
                ans.append(j)
    return ans


def solution(s):
    answer = sep_tuple(s)
    return answer
```

<br>

### 💾 느낀점

크기가 1인 집합부터 하나씩 크기가 커질 때마다 새로 등장하는 원소가 곧 튜플의 다음 원소라는 성질을 이용하면 간단히 복원할 수 있었다.
문자열 파싱을 직접 한 글자씩 처리했는데, 바깥 중괄호를 벗기고 `},{` 기준으로 `split`하는 방식을 쓰면 파싱 코드를 더 짧게 줄일 수도 있었을 것 같다.
정렬 기준을 집합 길이로 잡는 아이디어가 핵심이었던 문제였다.
