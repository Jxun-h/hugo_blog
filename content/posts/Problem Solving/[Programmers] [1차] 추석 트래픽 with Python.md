---
author: ["Jxun-h"]
title: "[Programmers] [1차] 추석 트래픽 with Python"
date: "2026-12-18 15:40:00+09:00"
description: ""
summary: ""
tags: ["PS", "구현", "문자열", "프로그래머스"]
categories: ["Algorithm"]
series: ["Programmers"]
ShowToc: false
---

<br>

## 📌 <a href="https://school.programmers.co.kr/learn/courses/30/lessons/17676" target="_blank">Programmers 17676 [1차] 추석 트래픽</a>

<br>

### 💡 조건

1. `lines` 배열에는 `1 <= N <= 2,000`개의 로그 문자열이 응답완료시간 `S` 기준 오름차순으로 주어진다.
2. 각 로그는 `2016-09-15 hh:mm:ss.sss Ts` 형식이며, 처리시간 `T`는 `0.001 <= T <= 3.000`초로 시작 시각과 끝 시각을 모두 포함한다.
3. 임의의 시각부터 1초(`1,000`밀리초) 구간 동안 처리 중인 요청의 최대 개수(초당 최대 처리량)를 구해 반환한다.
4. **구현 및 문자열 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```text
[
  "2016-09-15 01:00:04.001 2.0s",
  "2016-09-15 01:00:07.000 2s"
]
```

#### 실행결과 1

```text
1
```

#### 예제 2

```text
[
  "2016-09-15 01:00:04.002 2.0s",
  "2016-09-15 01:00:07.000 2s"
]
```

#### 실행결과 2

```text
2
```

#### 예제 3

```text
[
  "2016-09-15 20:59:57.421 0.351s",
  "2016-09-15 20:59:58.233 1.181s",
  "2016-09-15 20:59:58.299 0.8s",
  "2016-09-15 20:59:58.688 1.041s",
  "2016-09-15 20:59:59.591 1.412s",
  "2016-09-15 21:00:00.464 1.466s",
  "2016-09-15 21:00:00.741 1.581s",
  "2016-09-15 21:00:00.748 2.31s",
  "2016-09-15 21:00:00.966 0.381s",
  "2016-09-15 21:00:02.066 2.62s"
]
```

#### 실행결과 3

```text
7
```

<br>

### ⌨️ 문제 풀이

1. 각 로그의 응답완료시간 `arr[1]`을 `:` 기준으로 분리해 밀리초 단위의 `complete_time`으로 변환하고, 처리시간 `arr[2][:-1]`을 밀리초로 바꿔 `start_time = complete_time - (float(arr[2][:-1]) * 1000) + 1`로 계산해 `(start_time, complete_time)` 쌍을 `times`에 저장한다.
2. 초당 처리량이 변하는 지점은 각 요청의 시작 시각 또는 종료 시각이므로, `times`의 모든 `(start, end)`를 순회하며 `get_value(start, times)`와 `get_value(end, times)`를 호출해 최댓값 `answer`를 갱신한다.
3. `get_value(start, times)`는 `[start, start + 1000 - 1]` 구간과 겹치는 요청을 `start <= time[1] and end >= time[0]` 조건으로 세어 반환한다.

```python
end = start + 1000 - 1
for time in times:
    if start <= time[1] and end >= time[0]:
        res += 1
```

<br>

### 🖥 소스 코드

```py
def get_value(start, times):
    res = 0
    end = start + 1000 - 1
    for time in times:
        if start <= time[1] and end >= time[0]:
            res += 1
    return res


def solution(lines):
    times = []

    answer = 0

    for t in lines:
        arr = t.split()
        tmp = list(map(float, arr[1].split(':')))
        complete_time = tmp[0] * 3600 * 1000 + tmp[1] * 60 * 1000 + tmp[2] * 1000
        start_time = complete_time - (float(arr[2][:-1]) * 1000) + 1
        times.append((start_time, complete_time))

    for time in times:
        start, end = time
        answer = max(get_value(start, times), answer)
        answer = max(get_value(end, times), answer)

    return answer
```

<br>

### 💾 느낀점

시간을 모두 밀리초 단위로 환산하고 요청의 시작점과 끝점을 기준으로 1초 구간을 확인하는 방식으로 접근했다. 처리시간이 시작 시각과 끝 시각을 모두 포함하므로 `+ 1`과 `- 1` 경계 처리를 맞추는 부분이 핵심이었다. 부동소수점(`float`) 연산 대신 정수 연산으로 밀리초를 파싱하면 경계 오차 위험까지 더 깔끔하게 줄일 수 있을 것 같다.
