---
author: ["Jxun-h"]
title: "[Programmers] 짝수와 홀수 with Python"
date: "2026-12-18 15:11:45+09:00"
description: ""
summary: ""
tags: ["PS", "수학", "구현", "프로그래머스"]
categories: ["Algorithm"]
series: ["Programmers"]
ShowToc: false
---

<br>

## 📌 <a href="https://school.programmers.co.kr/learn/courses/30/lessons/12937" target="_blank">Programmers 12937 짝수와 홀수</a>

<br>

### 💡 조건

1.  `int` 범위의 정수 `num`이 짝수이면 `"Even"`, 홀수이면 `"Odd"`를 반환하는 문제다.

2.  `0`은 짝수로 취급한다.

3.  **수학, 구현 유형의 문제**

<br>

### 🔖 예제 및 실행결과

| num | return |
| --- | --- |
| 3 | "Odd" |
| 4 | "Even" |

<br>

### ⌨️ 문제 풀이

1.  나머지 연산 `num % 2 == 0`으로 짝수 여부를 확인한다. (`0 % 2 == 0`이므로 0도 짝수로 판별된다.)

    ```py
    if num % 2 == 0:
        return "Even"
    else:
        return "Odd"
    ```

2.  참이면 `"Even"`, 거짓이면 `"Odd"`를 반환한다.

<br>

### 🖥 소스 코드

```py
def solution(num):
    if num % 2 == 0:
        return "Even"
    else:
        return "Odd"
```

<br>

### 💾 느낀점

나머지 연산만으로 0과 음수까지 포함한 모든 정수의 홀짝을 바로 구분할 수 있었다. 가장 기본적인 분기 문제라 실수 없이 빠르게 작성했다.
