---
author: ["Jxun-h"]
title: "[Programmers] [3차] 압축 with Python"
date: "2026-12-18 15:30:40+09:00"
description: ""
summary: ""
tags: ["PS", "구현", "문자열", "프로그래머스"]
categories: ["Algorithm"]
series: ["Programmers"]
ShowToc: false
---

<br>

## 📌 <a href="https://school.programmers.co.kr/learn/courses/30/lessons/17684" target="_blank">Programmers 17684 [3차] 압축</a>

<br>

### 💡 조건

1. 영문 대문자로만 이루어진 문자열 `msg`(길이 1 이상 1,000 이하)가 주어진다.
2. 사전은 `A`~`Z`에 대해 색인 번호 `1`~`26`으로 초기화되어 있다.
3. 현재 입력에서 사전에 등록된 가장 긴 문자열 `w`를 찾아 색인 번호를 출력하고 입력에서 제거하며, 다음 글자 `c`가 남아 있으면 `w+c`를 사전에 다음 번호로 등록한다.
4. 입력을 모두 처리한 뒤 출력된 색인 번호 배열을 반환해야 한다.
5. **구현 / 문자열 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 실행결과 예시

| msg | answer |
| --- | --- |
| KAKAO | [11, 1, 27, 15] |
| TOBEORNOTTOBEORTOBEORNOT | [20, 15, 2, 5, 15, 18, 14, 15, 20, 27, 29, 31, 36, 30, 32, 34] |
| ABABABABABABABAB | [1, 2, 27, 29, 28, 31, 30] |

<br>

### ⌨️ 문제 풀이

1. 딕셔너리 컴프리헨션으로 `A`~`Z`를 `1`~`26`에 매핑한 `base_dict`를 만들고, 새로 등록할 번호 `num = 27`을 초기화한다.
2. `msg`가 빌 때까지 반복하며 `t = 1`부터 시작해 `msg[:t]`가 `base_dict`에 있고 `t <= len(msg)`인 동안 `t`를 증가시킨다.
3. 조건을 벗어난 시점에서 `t -= 1`을 해 사전에 존재하는 최장 접두사 `msg[:t]`의 길이를 확정한다.
4. `base_dict[msg[:t]]`를 `answer`에 추가하고, `base_dict[msg[:t + 1]] = num`으로 새 단어를 등록한 뒤 `num += 1`, `msg = msg[t:]`로 남은 문자열을 갱신한다.
5. 반복이 종료되면 색인 번호 리스트 `answer`를 반환한다.

<br>

### 🖥 소스 코드

```py
def solution(msg):
    answer = []

    base_dict = {chr(e + 64): e for e in range(1, 27)}
    num = 27

    while msg:
        t = 1
        while msg[:t] in base_dict.keys() and t <= len(msg):
            t += 1
        t -= 1

        answer.append(base_dict[msg[:t]])
        base_dict[msg[:t + 1]] = num
        num += 1
        msg = msg[t:]

    return answer
```

<br>

### 💾 느낀점

LZW 압축 과정을 지문 그대로 따라가며 현재 `msg`에서 사전에 있는 가장 긴 접두사 길이 `t`를 찾는 방식으로 구현했다.
매 단계마다 문자열을 슬라이싱해 `msg = msg[t:]`로 줄여 나가니 현재 처리 위치를 따로 관리할 필요가 없어 코드가 짧아졌다.
마지막 글자를 처리할 때 `msg[:t + 1]`이 `msg[:t]`와 같아져 사전에 덮어쓰지만 곧바로 반복이 종료되어 결과에는 영향이 없었다.
