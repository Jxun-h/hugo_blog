---
author: ["Jxun-h"]
title: "[Programmers] [3차] n진수 게임 with Python"
date: "2026-12-18 15:30:50+09:00"
description: ""
summary: ""
tags: ["PS", "구현", "수학", "프로그래머스"]
categories: ["Algorithm"]
series: ["Programmers"]
ShowToc: false
---

<br>

## 📌 <a href="https://school.programmers.co.kr/learn/courses/30/lessons/17687" target="_blank">Programmers 17687 [3차] n진수 게임</a>

<br>

### 💡 조건

1. 진법 `n`(2~16), 미리 구할 숫자의 개수 `t`(1~1,000), 참가 인원 `m`(2~100), 튜브의 순서 `p`(1~`m`)가 주어진다.
2. 0부터 시작해 1씩 증가하는 정수를 `n`진법으로 변환하고, 각 자릿수를 한 글자씩 차례대로 말한다.
3. 10~15에 해당하는 자릿수는 대문자 `A`~`F`로 표기한다.
4. 튜브가 자신의 순서에 말해야 할 숫자 `t`개를 이어 붙인 문자열을 반환해야 한다.
5. **구현 / 수학 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 실행결과 예시

| n | t | m | p | result |
| --- | --- | --- | --- | --- |
| 2 | 4 | 2 | 1 | "0111" |
| 16 | 16 | 2 | 1 | "02468ACE11111111" |
| 16 | 16 | 2 | 2 | "13579BDF01234567" |

<br>

### ⌨️ 문제 풀이

1. `convert(n, base)` 재귀 함수에서 문자열 `T = "0123456789ABCDEF"`과 `divmod(n, base)`를 사용해 정수 `n`을 `base`진법 문자열로 변환한다.
2. `solution`에서는 `i = 0`부터 1씩 늘려가며 `convert(i, n)` 결과를 `numbers`에 이어 붙여 필요한 길이를 확보한다.
3. 시작 인덱스 `idx = p - 1`에서 출발해 `t`번 반복하면서 `numbers[idx]`를 `answer`에 붙이고 `idx += m`으로 다음 차례 위치로 이동한다.
4. 완성된 문자열 `answer`를 반환한다.

<br>

### 🖥 소스 코드

```py
def convert(n, base):
    T = "0123456789ABCDEF"
    q, r = divmod(n, base)
    if q == 0:
        return T[r]
    else:
        return convert(q, base) + T[r]


def solution(n, t, m, p):
    answer = ''
    numbers = ''
    idx = p - 1
    i = 0

    while len(numbers) < t * m * p:
        numbers += convert(i, n)
        i += 1

    for _ in range(t):
        answer += numbers[idx]
        idx += m

    return answer
```

<br>

### 💾 느낀점

진법 변환 함수 `convert`를 재귀로 간단하게 만들어 두고, 0부터 차례로 문자열에 이어 붙인 뒤 `m` 간격으로 뽑아내는 방식으로 풀었다.
문자열 길이를 `t * m * p`까지 채우도록 잡았는데 실제로는 `t * m` 길이만 있어도 충분해서 불필요하게 길게 생성한 부분은 아쉬움이 남는다.
그래도 진법 변환 로직과 순번 인덱싱을 분리해 두니 전체 흐름을 실수 없이 작성할 수 있었다.
