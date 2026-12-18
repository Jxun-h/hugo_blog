---
author: ["Jxun-h"]
title: "[Programmers] 서울에서 김서방 찾기 with Python"
date: "2026-12-18 15:10:45+09:00"
description: ""
summary: ""
tags: ["PS", "문자열", "구현", "프로그래머스"]
categories: ["Algorithm"]
series: ["Programmers"]
ShowToc: false
---

<br>

## 📌 <a href="https://school.programmers.co.kr/learn/courses/30/lessons/12919" target="_blank">Programmers 12919 서울에서 김서방 찾기</a>

<br>

### 💡 조건

1.  문자열 배열 `seoul`의 원소 중 `"Kim"`의 위치 `x`를 찾아 `"김서방은 x에 있다"` 형식의 문자열을 반환하는 문제다.

2.  `seoul`은 길이 1 이상 1000 이하의 배열이며, 각 원소는 길이 1 이상 20 이하의 문자열이다.

3.  `"Kim"`은 `seoul` 안에 반드시 오직 한 번만 등장한다.

4.  **문자열, 구현 유형의 문제**

<br>

### 🔖 예제 및 실행결과

| seoul | return |
| --- | --- |
| ["Jane", "Kim"] | "김서방은 1에 있다" |

<br>

### ⌨️ 문제 풀이

1.  `for x in range(len(seoul))`로 배열의 인덱스를 처음부터 끝까지 순회한다.

2.  각 원소가 `"Kim"`에 해당하는지 확인한 뒤, 찾으면 인덱스 `x`를 문자열로 변환해 결과 문장을 만들어 즉시 반환한다.

    ```py
    for x in range(len(seoul)):
        if seoul[x] in "Kim":
            return "김서방은 "+ str(x) + "에 있다"
    ```

<br>

### 🖥 소스 코드

```py
def solution(seoul):
    for x in range(len(seoul)):
        if seoul[x] in "Kim":
            return "김서방은 "+ str(x) + "에 있다"
```

<br>

### 💾 느낀점

배열에서 원하는 문자열의 인덱스를 찾아 서식에 맞춰 출력하는 기본 문제였다. 다만 제출 코드에서 `seoul[x] in "Kim"`으로 비교했는데, `"K"`나 `"im"` 같은 부분 문자열이 앞에 들어오면 오동작할 수 있어서 `seoul[x] == "Kim"`이나 `seoul.index("Kim")`을 쓰는 것이 안전하다.
