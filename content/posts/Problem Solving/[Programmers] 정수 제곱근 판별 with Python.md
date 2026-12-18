---
author: ["Jxun-h"]
title: "[Programmers] 정수 제곱근 판별 with Python"
date: "2026-12-18 15:11:35+09:00"
description: ""
summary: ""
tags: ["PS", "수학", "구현", "프로그래머스"]
categories: ["Algorithm"]
series: ["Programmers"]
ShowToc: false
---

<br>

## 📌 <a href="https://school.programmers.co.kr/learn/courses/30/lessons/12934" target="_blank">Programmers 12934 정수 제곱근 판별</a>

<br>

### 💡 조건

1.  1 이상 50,000,000,000,000 이하인 양의 정수 `n`이 어떤 양의 정수 `x`의 제곱인지 판별하는 문제다.

2.  `n`이 양의 정수 `x`의 제곱이라면 `(x + 1)`의 제곱을, 아니라면 `-1`을 반환한다.

3.  **수학, 구현 유형의 문제**

<br>

### 🔖 예제 및 실행결과

| n | return |
| --- | --- |
| 121 | 144 |
| 3 | -1 |

<br>

### ⌨️ 문제 풀이

1.  `math` 모듈을 `m`으로 불러온 뒤 `p = m.sqrt(n)`으로 `n`의 제곱근을 구한다.

2.  실수형 메서드 `p.is_integer()`로 `p`가 정수인지 판별한다.

    ```py
    p = m.sqrt(n)
    if p.is_integer():
        return pow(p+1, 2)
    else:
        return -1
    ```

3.  정수이면 `pow(p+1, 2)`를, 아니면 `-1`을 반환한다.

<br>

### 🖥 소스 코드

```py
import math as m

def solution(n):
    p = m.sqrt(n)
    if p.is_integer():
        return pow(p+1, 2)
    else:
        return -1
```

<br>

### 💾 느낀점

`float.is_integer()`를 이용하니 제곱수 판별 조건이 깔끔하게 떨어졌다. 다만 `pow(p+1, 2)`는 실수형을 반환하므로 `int(p + 1) ** 2`나 `math.isqrt(n)`을 써서 정확히 정수형을 돌려주는 습관을 들이는 편이 더 안전할 것 같다.
