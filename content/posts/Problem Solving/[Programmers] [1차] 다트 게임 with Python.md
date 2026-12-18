---
author: ["Jxun-h"]
title: "[Programmers] [1차] 다트 게임 with Python"
date: "2026-12-18 15:20:35+09:00"
description: ""
summary: ""
tags: ["PS", "문자열", "구현", "프로그래머스"]
categories: ["Algorithm"]
series: ["Programmers"]
ShowToc: false
---

<br>

## 📌 <a href="https://school.programmers.co.kr/learn/courses/30/lessons/17682" target="_blank">Programmers 17682 [1차] 다트 게임</a>

<br>

### 💡 조건

1. 총 3번의 기회가 `"점수|보너스|[옵션]"` 형식으로 이어진 문자열 `dartResult`가 주어진다.
2. 점수는 `0`~`10`의 정수이며, 보너스 `S`, `D`, `T`는 각각 1제곱, 2제곱, 3제곱을 의미한다.
3. 옵션 `*`은 해당 점수와 직전 점수를 각 2배로 만들고(첫 기회면 해당 점수만 2배), `#`은 해당 점수를 마이너스 처리하며 중첩 적용이 가능하다.
4. 3번의 기회에서 얻은 최종 점수의 합계를 반환한다.
5. **문자열, 구현 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 실행결과 예시

| 예제 | dartResult | answer | 설명 |
| --- | --- | --- | --- |
| 1 | 1S2D*3T | 37 | 11 * 2 + 22 * 2 + 33 |
| 2 | 1D2S#10S | 9 | 12 + 21 * (-1) + 101 |
| 3 | 1D2S0T | 3 | 12 + 21 + 03 |
| 4 | 1S*2T*3S | 23 | 11 * 2 * 2 + 23 * 2 + 31 |
| 5 | 1D#2S*3S | 5 | 12 * (-1) * 2 + 21 * 2 + 31 |
| 6 | 1T2D3D# | -4 | 13 + 22 + 32 * (-1) |
| 7 | 1D2S3T* | 59 | 12 + 21 * 2 + 33 * 2 |

<br>

### ⌨️ 문제 풀이

1. 보조 함수 `get_calc(s)`는 보너스 문자 `S`, `D`, `T`를 각각 `""`, `"**2"`, `"**3"`으로 치환한 뒤 길이가 1보다 크면 `eval(s)`, 아니면 `int(s)`로 점수를 계산한다.
2. `dartResult`를 문자 `i` 단위로 순회하며 현재 세트의 문자열을 `stack`에 누적하고, 새 세트의 숫자가 시작될 때(`stack != '' and i.isdigit() and not stack[-1].isnumeric()`) 이전 `stack`을 계산해 `answer`에 추가한 뒤 `stack`을 새 숫자로 초기화한다.
3. 숫자(`10`의 두 번째 자리 포함)와 알파벳 보너스는 `stack`에 이어 붙이고, `'*'`가 나오면 현재 세트를 `answer`에 넣은 뒤 `idx`와 `idx - 1` 위치의 점수를 최대 2개까지 2배로 갱신한다.
4. `'#'`가 나오면 `get_calc(stack) * -1`을 `answer`에 추가하고, 매 반복마다 `idx = len(answer)`를 갱신한다.
5. 반복 종료 후 `stack`에 남은 마지막 세트가 있으면 계산해 `answer`에 더한 뒤 `sum(answer)`를 반환한다.

<br>

### 🖥 소스 코드

```py
def get_calc(s):
    s = s.replace("S", "")
    s = s.replace("D", "**2")
    s = s.replace("T", "**3")

    if len(s) > 1:
        return eval(s)
    else:
        return int(s)


def solution(dartResult):
    answer = []
    stack = ''
    idx = 0

    for i in dartResult:
        if stack != '' and i.isdigit() and not stack[-1].isnumeric():
            answer.append(get_calc(stack))
            stack = '' + i


        elif i.isdigit():
            stack += i

        elif chr(96) < i.lower() < chr(123):
            stack += i

        elif i == '*':
            answer.append(get_calc(stack))
            for i in range(2):
                if idx - i < 0:
                    break
                answer[idx - i] *= 2

            stack = ''
            idx += 1

        elif i == '#':
            answer.append(get_calc(stack) * -1)
            stack = ''

        else:
            stack += i
            answer.append(get_calc(stack))
            idx += 1
            stack = ''

        idx = len(answer)
        
    if stack != '':
        answer.append(get_calc(stack))

    return sum(answer)
```

<br>

### 💾 느낀점

두 자릿수 점수인 `10`과 직전 점수에 영향을 주는 `*` 옵션을 문자 순회 과정에서 상태 분기로 직접 파싱해 해결했다.
정규표현식으로 세트를 한 번에 분리하고 `eval` 대신 거듭제곱 딕셔너리를 쓰면 가독성과 안전성을 모두 높일 수 있을 것 같다.
