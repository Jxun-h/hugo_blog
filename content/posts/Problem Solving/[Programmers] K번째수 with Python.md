---
author: ["Jxun-h"]
title: "[Programmers] K번째수 with Python"
date: "2026-12-18 15:20:45+09:00"
description: ""
summary: ""
tags: ["PS", "정렬", "프로그래머스"]
categories: ["Algorithm"]
series: ["Programmers"]
ShowToc: false
---

<br>

## 📌 <a href="https://school.programmers.co.kr/learn/courses/30/lessons/42748" target="_blank">Programmers 42748 K번째수</a>

<br>

### 💡 조건

1. 정수 배열 `array`(길이 `1` 이상 `100` 이하)와 `[i, j, k]` 형태의 명령어 2차원 배열 `commands`(길이 `1` 이상 `50` 이하)가 주어진다.
2. 각 명령마다 `array`의 `i`번째부터 `j`번째까지 자른 부분 배열을 오름차순 정렬했을 때 `k`번째 숫자를 구한다.
3. 모든 명령의 결과를 순서대로 담은 배열을 반환한다.
4. **정렬 유형의 문제**

<br>

### 🔖 예제 및 실행결과

| array | commands | return |
| --- | --- | --- |
| [1, 5, 2, 6, 3, 7, 4] | [[2, 5, 3], [4, 4, 1], [1, 7, 3]] | [5, 6, 3] |

<br>

### ⌨️ 문제 풀이

1. `commands`의 각 원소 `step`을 순회하며 1-based 인덱스를 0-based 슬라이싱에 맞게 `start = step[0] - 1`, `end = step[1]`, `idx = step[2] - 1`로 변환한다.
2. `tmp_arr = sorted(array[start:end])`로 부분 배열을 슬라이싱하고 오름차순 정렬한다.
3. 정렬된 `tmp_arr`에서 `tmp_arr[idx]`를 꺼내 `answer`에 추가하고 최종 리스트를 반환한다.

<br>

### 🖥 소스 코드

```py
def solution(array, commands):

    answer = []

    for step in commands:
        start = step[0] - 1
        end = step[1]
        idx = step[2] - 1

        tmp_arr = sorted(array[start:end])

        answer.append(tmp_arr[idx])

    return answer
```

<br>

### 💾 느낀점

1-based 인덱스를 파이썬 슬라이싱 구간 `[start:end]`로 옮길 때 시작 인덱스만 `1`을 빼주면 된다는 점을 정리해 두고 구현했다.
배열과 명령어 크기가 작아 매 명령마다 슬라이싱 후 `sorted`를 호출해도 부담 없이 동작했다.
