---
author: ["Jxun-h"]
title: "[Programmers] [1차] 셔틀버스 with Python"
date: "2026-12-18 15:40:05+09:00"
description: ""
summary: ""
tags: ["PS", "구현", "정렬", "프로그래머스"]
categories: ["Algorithm"]
series: ["Programmers"]
ShowToc: false
---

<br>

## 📌 <a href="https://school.programmers.co.kr/learn/courses/30/lessons/17678" target="_blank">Programmers 17678 [1차] 셔틀버스</a>

<br>

### 💡 조건

1. 셔틀은 `09:00`부터 총 `n`회(`1 <= n <= 10`), `t`분 간격(`1 <= t <= 60`)으로 도착하며 한 셔틀에는 최대 `m`명(`1 <= m <= 45`)이 탑승할 수 있다.
2. 크루 도착 시각 목록 `timetable`(`1 <= len <= 2,000`, `HH:MM`)이 주어지며, 셔틀 도착 시각까지 줄을 선 크루가 순서대로 탑승한다.
3. 콘은 같은 시각에 도착한 크루 중 가장 뒤에 서며, 셔틀을 타고 사무실에 갈 수 있는 가장 늦은 도착 시각을 `HH:MM` 형식으로 반환한다.
4. **구현 및 정렬 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 실행결과 예시

| n | t | m | timetable | answer |
| --- | --- | --- | --- | --- |
| 1 | 1 | 5 | ["08:00", "08:01", "08:02", "08:03"] | "09:00" |
| 2 | 10 | 2 | ["09:10", "09:09", "08:00"] | "09:09" |
| 2 | 1 | 2 | ["09:00", "09:00", "09:00", "09:00"] | "08:59" |
| 1 | 1 | 5 | ["00:01", "00:01", "00:01", "00:01", "00:01"] | "00:00" |
| 1 | 1 | 1 | ["23:59"] | "09:00" |
| 10 | 60 | 45 | ["23:59","23:59", "23:59", "23:59", "23:59", "23:59", "23:59", "23:59", "23:59", "23:59", "23:59", "23:59", "23:59", "23:59", "23:59", "23:59"] | "18:00" |

<br>

### ⌨️ 문제 풀이

1. `timetable`의 모든 `HH:MM` 문자열을 `int(time[:2]) * 60 + int(time[3:5])`로 분 단위 정수로 변환한 뒤 오름차순 정렬하고, 마지막 셔틀 도착 시각 `last_time = (60 * 9) + (n - 1) * t`를 구한다.
2. `0`부터 `n - 1`까지 배차 횟수만큼 반복하면서, 남은 크루 수가 `m`명 미만이면 마지막 셔틀에 자리가 남으므로 `last_time`을 `'%02d:%02d'` 형식으로 바로 반환한다.
3. 마지막 배차(`i == n - 1`)에 도달했을 때 `timetable[0] <= last_time`이면 `last_time = timetable[m - 1] - 1`로 갱신해 반환하고, 이전 배차에서는 인덱스 `m - 1`부터 `0`까지 역순으로 순회하며 `bus_arrive = (60 * 9) + i * t` 이하에 도착한 크루를 `del timetable[j]`로 제거한다.

```python
for j in range(m - 1, -1, -1):
    bus_arrive = (60 * 9) + i * t
    if timetable[j] <= bus_arrive:
        del timetable[j]
```

<br>

### 🖥 소스 코드

```py
def solution(n, t, m, timetable):
    # 시간을 분단위로 변경 예) 10:00 => 600
    timetable = [int(time[:2]) * 60 + int(time[3:5]) for time in timetable]
    timetable.sort()  # timetable을 정렬
    last_time = (60 * 9) + (n - 1) * t  # 마지막 배차의 시간표 (분단위)

    for i in range(n):  # 배차 횟수만큼 반복
        if len(timetable) < m:  # timetable의 길이가 태울 수 있는 인원보다 적으면
            return '%02d:%02d' % (last_time // 60, last_time % 60)
        if i == n - 1:  # 마지막 배차일 경우
            if timetable[0] <= last_time:  # timetable에 마지막 배차 때 우선순위가 높은 크루가 있다면
                last_time = timetable[m - 1] - 1  # 마지막 탑승자보다 1초 빠르게 한다
            return '%02d:%02d' % (last_time // 60, last_time % 60)
        for j in range(m - 1, -1, -1):  # del로 인한 index 변화에 영향을 주지 않기위해서 거꾸로 반복
            bus_arrive = (60 * 9) + i * t  # 다음 배차 시간 (분단위)
            if timetable[j] <= bus_arrive:  # 다음 배차시간보다 작거나 같은 시간을 가진 timetable 요소를 삭제
                del timetable[j]  # timetable에서 다음 배차를 못하는 크루를 삭제
```

<br>

### 💾 느낀점

시각을 분 단위 정수로 바꿔 정렬한 뒤 회차별로 탑승 크루를 앞에서부터 제거하며 시뮬레이션했다. 마지막 배차에서 `timetable[0]`만 비교하고 `timetable[m - 1] - 1`을 쓰는 부분은 마지막 버스 이후 도착하는 크루가 섞여 있을 때 `timetable[m - 1] <= last_time` 조건으로 검사해야 더 안전하다는 점을 다시 확인했다.
