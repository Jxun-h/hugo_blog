---
author: ["Jxun-h"]
title: "[Programmers] 완주하지 못한 선수 with Python"
date: "2026-12-18 15:20:40+09:00"
description: ""
summary: ""
tags: ["PS", "해시", "프로그래머스"]
categories: ["Algorithm"]
series: ["Programmers"]
ShowToc: false
---

<br>

## 📌 <a href="https://school.programmers.co.kr/learn/courses/30/lessons/42576" target="_blank">Programmers 42576 완주하지 못한 선수</a>

<br>

### 💡 조건

1. 마라톤 참가자 이름 배열 `participant`(길이 `1` 이상 `100,000` 이하)와 완주자 배열 `completion`(길이 `participant - 1`)이 주어진다.
2. 참가자 중에는 동명이인이 있을 수 있으며, 단 한 명만 완주하지 못한다.
3. 완주하지 못한 선수의 이름을 반환한다.
4. **해시 유형의 문제**

<br>

### 🔖 예제 및 실행결과

| participant | completion | return |
| --- | --- | --- |
| ["leo", "kiki", "eden"] | ["eden", "kiki"] | "leo" |
| ["marina", "josipa", "nikola", "vinko", "filipa"] | ["josipa", "filipa", "marina", "nikola"] | "vinko" |
| ["mislav", "stanko", "mislav", "ana"] | ["stanko", "ana", "mislav"] | "mislav" |

<br>

### ⌨️ 문제 풀이

1. `collections.Counter(participant)`와 `collections.Counter(completion)`으로 참가자와 완주자의 이름별 등장 횟수를 각각 해시 맵으로 집계한다.
2. 두 `Counter` 객체의 차집합 연산(`-`)을 수행하면 개수가 1 남는 미완주자 1명의 항목만 `answer`에 남는다.
3. `list(answer.keys())[0]`으로 남아 있는 키(선수 이름)를 꺼내 반환한다.

<br>

### 🖥 소스 코드

```py
import collections


def solution(participant, completion):
    answer = collections.Counter(participant) - collections.Counter(completion)
    return list(answer.keys())[0]
```

<br>

### 💾 느낀점

동명이인 처리를 위해 직접 딕셔너리를 증감하는 대신 `collections.Counter`의 뺄셈 연산을 사용해 간결하게 풀이했다.
시간 복잡도도 $O(N)$으로 제한 조건을 여유롭게 만족하는 깔끔한 해시 활용법이었다.
