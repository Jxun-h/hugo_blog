---
author: ["Jxun-h"]
title: "[Programmers] 가사 검색 with Python"
date: "2026-12-18 15:41:15+09:00"
description: ""
summary: ""
tags: ["PS", "이분 탐색", "문자열", "프로그래머스"]
categories: ["Algorithm"]
series: ["Programmers"]
ShowToc: false
---

<br>

## 📌 <a href="https://school.programmers.co.kr/learn/courses/30/lessons/60060" target="_blank">Programmers 60060 가사 검색</a>

<br>

### 💡 조건

1. 중복 없는 소문자 가사 단어 배열 `words`(`2 <= len <= 100,000`, 전체 길이 합 `1,000,000` 이하)와 와일드카드 `'?'`가 포함된 검색 키워드 배열 `queries`(`2 <= len <= 100,000`)가 주어진다.
2. `'?'`는 임의의 한 글자에 매치되며, 각 키워드에서 반드시 접두사 또는 접미사 중 한쪽에만 연속으로 등장한다.
3. 정확성과 효율성 테스트를 모두 통과하도록 각 쿼리에 매치되는 가사 단어의 개수를 순서대로 배열에 담아 반환한다.
4. **이분 탐색 및 문자열 유형의 문제**

<br>

### 🔖 예제 및 실행결과

| words | queries | result |
| --- | --- | --- |
| ["frodo", "front", "frost", "frozen", "frame", "kakao"] | ["fro??", "????o", "fr???", "fro???", "pro?"] | [3, 2, 4, 1, 0] |

<br>

### ⌨️ 문제 풀이

1. 단어 길이 최대치가 `10,000`이므로 길이별로 정방향 단어를 담는 `arr`과 뒤집은 단어를 담는 `reverse_arr`을 크기 `10001`의 2차원 리스트로 생성한다.
2. `words`의 각 단어 `w`를 `arr[len(w)]`에, `w[::-1]`을 `reverse_arr[len(w)]`에 넣은 뒤 모든 길이 버킷을 사전순으로 정렬한다.
3. `get_index(a, left, right)`는 정렬된 리스트 `a`에서 `bisect_right(a, right) - bisect_left(a, left)`로 `[left, right]` 범위에 속하는 단어 개수를 $O(\log N)$에 계산한다.
4. 각 쿼리 `q`에 대해 `'?'`가 접미사에 있으면(`q[0] != '?'`) `arr[len(q)]`에서 `q.replace('?', 'a')`와 `q.replace('?', 'z')` 사이 개수를 찾고, 접두사에 있으면 `reverse_arr[len(q)]`에서 뒤집은 쿼리 `q[::-1]`로 동일하게 개수를 구해 `answer`에 추가한다.

```python
if q[0] != '?':
    chk = get_index(arr[len(q)], q.replace('?', 'a'), q.replace('?', 'z'))
else:
    chk = get_index(reverse_arr[len(q)], q[::-1].replace('?', 'a'), q[::-1].replace('?', 'z'))
```

<br>

### 🖥 소스 코드

```py
from bisect import bisect_left, bisect_right


def get_index(a, left, right):
    rid = bisect_right(a, right)
    lid = bisect_left(a, left)
    return rid - lid


def solution(words, queries):
    answer = []
    reverse_arr = [[] for _ in range(10001)]
    arr = [[] for _ in range(10001)]

    for w in words:
        arr[len(w)].append(w)
        reverse_arr[len(w)].append(w[::-1])

    for i in range(10001):
        arr[i].sort()
        reverse_arr[i].sort()

    for q in queries:
        if q[0] != '?':
            chk = get_index(arr[len(q)], q.replace('?', 'a'), q.replace('?', 'z'))
        else:
            chk = get_index(reverse_arr[len(q)], q[::-1].replace('?', 'a'), q[::-1].replace('?', 'z'))
        answer.append(chk)

    return answer


words = ["frodo", "front", "frost", "frozen", "frame", "kakao"]
queries = ["fro??", "????o", "fr???", "fro???", "pro?"]

print(solution(words, queries))
```

<br>

### 💾 느낀점

단어를 길이별로 분리해 정방향과 역방향 리스트를 각각 정렬해 두면, 와일드카드 `'?'`를 `'a'`와 `'z'`로 치환해 `bisect_left`와 `bisect_right`만으로 범위 개수를 바로 구할 수 있었다. 트라이를 직접 구현하는 대신 파이썬 표준 라이브러리 `bisect`를 활용해 코드도 짧고 효율성 테스트까지 깔끔하게 통과했다.
