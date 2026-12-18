---
author: ["Jxun-h"]
title: "[Programmers] 약수의 합 with Python"
date: "2026-12-18 15:11:10+09:00"
description: ""
summary: ""
tags: ["PS", "수학", "정수론", "프로그래머스"]
categories: ["Algorithm"]
series: ["Programmers"]
ShowToc: false
---

<br>

## 📌 <a href="https://school.programmers.co.kr/learn/courses/30/lessons/12928" target="_blank">Programmers 12928 약수의 합</a>

<br>

### 💡 조건

1.  정수 `n`을 입력받아 `n`의 **모든 약수의 합**을 반환하는 문제다.

2.  `n`은 0 이상 3,000 이하인 정수이다.

3.  **수학, 정수론 유형의 문제**

<br>

### 🔖 예제 및 실행결과

| n | return |
| --- | --- |
| 12 | 28 |
| 5 | 6 |

<br>

### ⌨️ 문제 풀이

1.  리스트 컴프리헨션으로 `1`부터 `n`까지의 수 중 `n % x == 0`을 만족하는 약수만 모아 `a`에 저장한다.

    ```py
    a = [x for x in range(1, n+1) if n % x == 0]
    for x in a: answer += int(x)
    ```

2.  `a`의 원소를 순회하며 `answer`에 모두 더해 반환한다. `n`이 0인 경우에도 `range(1, 1)`이 비어 있어 `0`이 정상적으로 반환된다.

<br>

### 🖥 소스 코드

```py
def solution(n):
    answer = 0
    a = [x for x in range(1, n+1) if n % x == 0]
    for x in a: answer += int(x)
    return answer


print(solution(12))
```

<br>

### 💾 느낀점

`n`의 최대값이 3,000이라 1부터 `n`까지 전부 나누어 보아도 충분히 여유롭게 통과했다. 입력 범위가 더 큰 문제라면 제곱근까지만 순회해 약수 쌍을 함께 더하는 $O(\sqrt{N})$ 방식으로 최적화해야 할 것이다.
