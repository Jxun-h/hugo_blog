---
author: ["Jxun-h"]
title: "[Programmers] 가장 큰 수 with Python"
date: "2026-12-18 15:31:05+09:00"
description: ""
summary: ""
tags: ["PS", "정렬", "프로그래머스"]
categories: ["Algorithm"]
series: ["Programmers"]
ShowToc: false
---

<br>

## 📌 <a href="https://school.programmers.co.kr/learn/courses/30/lessons/42746" target="_blank">Programmers 42746 가장 큰 수</a>

<br>

### 💡 조건

1. 0 이상 1,000 이하의 정수가 담긴 배열 `numbers`(길이 1 이상 100,000 이하)가 주어진다.
2. 배열의 정수를 이어 붙여 만들 수 있는 가장 큰 수를 문자열 형태로 반환해야 한다.
3. 모든 원소가 `0`인 경우 `"000"`이 아니라 `"0"`을 반환해야 한다.
4. **정렬 유형의 문제**

<br>

### 🔖 예제 및 실행결과

| numbers | return |
| --- | --- |
| [6, 10, 2] | "6210" |
| [3, 30, 34, 5, 9] | "9534330" |

<br>

### ⌨️ 문제 풀이

1. 각 `number`를 문자열 `temp`로 바꾼 뒤, 길이가 4 이상이 될 때까지 `temp += temp`로 반복 확장한다.
2. 원소 최대값이 1,000(4자리)이므로 앞 4자리 `temp[:4]`를 정렬 키로 삼아 `[temp[:4], number]` 형태로 `result`에 저장한다.
3. `sorted(result, reverse=True)`로 내림차순 정렬한 뒤 원본 숫자들을 문자열로 이어 붙인다.
4. `[0, 0]`처럼 0으로만 구성된 입력이 `"00"`이 되는 것을 막기 위해 `str(int(...))`로 변환해 반환한다.

<br>

### 🖥 소스 코드

```py
def solution(numbers):
    result = []

    for number in numbers:
        temp = str(number)

        while len(temp) < 4:
            temp += temp

        result.append([temp[:4], number])

    return str(int(''.join([str(x[1]) for x in sorted(result, reverse=True)])))
```

<br>

### 💾 느낀점

단순 문자열 내림차순 정렬로는 `3`과 `30` 같은 자릿수 차이를 올바르게 비교할 수 없어서, 숫자를 반복 확장해 앞 4자리를 비교하는 방식으로 정렬 기준을 잡았다.
원소 범위가 1,000 이하라는 제한 사항 덕분에 4자리 기준 비교가 깔끔하게 들어맞았다.
마지막에 `str(int(...))` 처리를 해 두어 모든 원소가 0인 엣지 케이스까지 안전하게 넘길 수 있었다.
