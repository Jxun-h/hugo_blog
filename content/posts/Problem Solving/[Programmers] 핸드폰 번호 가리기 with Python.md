---
author: ["Jxun-h"]
title: "[Programmers] 핸드폰 번호 가리기 with Python"
date: "2026-12-18 15:20:05+09:00"
description: ""
summary: ""
tags: ["PS", "문자열", "구현", "프로그래머스"]
categories: ["Algorithm"]
series: ["Programmers"]
ShowToc: false
---

<br>

## 📌 <a href="https://school.programmers.co.kr/learn/courses/30/lessons/12948" target="_blank">Programmers 12948 핸드폰 번호 가리기</a>

<br>

### 💡 조건

1. 길이 `4` 이상 `20` 이하의 전화번호 문자열 `phone_number`가 주어진다.
2. 뒷 `4`자리를 제외한 앞부분 숫자를 모두 `*`로 가린 문자열을 반환한다.
3. **문자열, 구현 유형의 문제**

<br>

### 🔖 예제 및 실행결과

| phone_number | return |
| --- | --- |
| "01033334444" | "*******4444" |
| "027778888" | "*****8888" |

<br>

### ⌨️ 문제 풀이

1. `phone_number`를 `list(phone_number)`로 문자 리스트 `a`로 변환한다.
2. `b = ['*'] * len(a[:-4])`로 뒷 `4`자리를 제외한 길이만큼 `*` 리스트를 만들고, `b += a[-4:]`로 마지막 `4`글자를 이어 붙인다.
3. `b`의 원소를 빈 문자열 `answer`에 차례로 더해 완성된 문자열을 반환한다.

<br>

### 🖥 소스 코드

```py
def solution(phone_number):
    a = list(phone_number)
    b = ['*'] * len(a[:-4])
    b += a[-4:]
    answer = ""
    for x in b:
        answer += x
    return answer
```

<br>

### 💾 느낀점

슬라이싱 `a[:-4]`와 `a[-4:]`를 활용하면 전화번호 길이가 `4`인 경우에도 빈 앞부분이 자연스럽게 처리된다.
리스트로 변환하지 않고 문자열 자체에 `'*' * (len(phone_number) - 4) + phone_number[-4:]`를 적용하면 코드가 한층 깔끔해질 것 같다.
