---
author: ["Jxun-h"]
title: "[Programmers] 직사각형 별찍기 with Python"
date: "2026-12-18 15:20:20+09:00"
description: ""
summary: ""
tags: ["PS", "구현", "프로그래머스"]
categories: ["Algorithm"]
series: ["Programmers"]
ShowToc: false
---

<br>

## 📌 <a href="https://school.programmers.co.kr/learn/courses/30/lessons/12969" target="_blank">Programmers 12969 직사각형 별찍기</a>

<br>

### 💡 조건

1. 표준 입력으로 `1,000` 이하의 두 자연수 `n`(가로 길이)과 `m`(세로 길이)이 공백으로 구분되어 주어진다.
2. 별(`*`) 문자를 이용해 가로 `n`, 세로 `m` 크기의 직사각형을 표준 출력으로 출력한다.
3. **구현 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```text
5 3
```

#### 실행결과 1

```text
*****
*****
*****
```

<br>

### ⌨️ 문제 풀이

1. `a, b = map(int, input().strip().split(' '))`으로 가로 길이 `a`와 세로 길이 `b`를 입력받는다.
2. 바깥 반복문 `for x in range(0, b)`로 세로 줄 수만큼 반복하면서 빈 문자열 `star`를 초기화한다.
3. 안쪽 반복문 `for y in range(0, a)`로 `star += '*'`를 누적한 뒤 한 줄씩 `print(star)`로 출력한다.

<br>

### 🖥 소스 코드

```py
a, b = map(int, input().strip().split(' '))
for x in range(0, b):
    star = ""
    for y in range(0,a):
        star += '*'
    print(star)
```

<br>

### 💾 느낀점

이중 `for`문으로 행과 열을 직접 순회하며 직사각형을 출력하는 가장 기본적인 구조로 풀이했다.
파이썬 문자열 곱셈을 활용하면 `('*' * a + '\n') * b`처럼 반복문 없이도 간결하게 표현할 수 있을 것이다.
