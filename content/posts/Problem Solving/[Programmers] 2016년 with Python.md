---
author: ["Jxun-h"]
title: "[Programmers] 2016년 with Python"
date: "2026-12-18 15:10:00+09:00"
description: ""
summary: ""
tags: ["PS", "구현", "수학", "프로그래머스"]
categories: ["Algorithm"]
series: ["Programmers"]
ShowToc: false
---

<br>

## 📌 <a href="https://school.programmers.co.kr/learn/courses/30/lessons/12901" target="_blank">Programmers 12901 2016년</a>

<br>

### 💡 조건

1.  2016년 1월 1일이 금요일일 때, 2016년 `a`월 `b`일이 무슨 요일인지 구하는 문제다.

2.  요일 이름은 일요일부터 토요일까지 `SUN`, `MON`, `TUE`, `WED`, `THU`, `FRI`, `SAT` 문자열로 반환한다.

3.  2016년은 **윤년**이므로 2월이 29일까지 있으며, `a`월 `b`일은 실제로 존재하는 날짜만 주어진다.

4.  **구현, 수학 유형의 문제**

<br>

### 🔖 예제 및 실행결과

| a | b | result |
| --- | --- | --- |
| 5 | 24 | "TUE" |

<br>

### ⌨️ 문제 풀이

1.  2016년 1월 1일이 금요일이므로 금요일부터 시작하는 요일 배열 `day`와 윤년 기준 월별 일수 배열 `mon`을 미리 정의한다.

    ```py
    day = ["FRI", "SAT", "SUN", "MON", "TUE", "WED", "THU"]
    mon = [31, 29, 31, 30, 31, 30, 31, 31, 30, 31, 30, 31]
    ```

2.  `for mon_step in range(a-1)`로 1월부터 `a-1`월까지의 일수를 `month`에 누적하고, 마지막에 `b`일을 더해 1월 1일부터의 총 경과 일수를 구한다.

3.  1월 1일(`month == 1`)이 `day[0]`에 대응되도록 `step = month % 7 - 1`로 인덱스를 계산한다.  
    `month % 7`이 0이면 `step`이 `-1`이 되는데, 파이썬의 음수 인덱싱 덕분에 `day[-1]`인 `"THU"`가 자연스럽게 반환된다.

<br>

### 🖥 소스 코드

```py
def solution(a, b):
    month = 0

    day = ["FRI", "SAT", "SUN", "MON", "TUE", "WED", "THU"]
    mon = [31, 29, 31, 30, 31, 30, 31, 31, 30, 31, 30, 31]

    for mon_step in range(a-1):
        month += mon[mon_step]

    month += b

    step = month % 7 -1

    return day[step]

print(solution(5, 24))
```

<br>

### 💾 느낀점

윤년 조건 때문에 2월 일수를 29일로 맞추는 것이 핵심이었다. `month % 7 - 1`이 0일 때 `-1`이 되어 파이썬 음수 인덱스로 목요일에 딱 맞아떨어진 점은 편했지만, `(month - 1) % 7`처럼 의도가 바로 드러나게 적는 편이 더 깔끔할 것 같다.
