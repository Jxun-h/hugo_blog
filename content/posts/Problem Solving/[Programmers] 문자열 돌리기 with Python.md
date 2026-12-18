---
author: ["Jxun-h"]
title: "[Programmers] 문자열 돌리기 with Python"
date: "2026-12-18 15:01:05+09:00"
description: ""
summary: ""
tags: ["PS", "문자열", "구현", "프로그래머스"]
categories: ["Algorithm"]
series: ["Programmers"]
ShowToc: false
---

<br>

## 📌 <a href="https://school.programmers.co.kr/learn/courses/30/lessons/181945" target="_blank">Programmers 181945 문자열 돌리기</a>

<br>

### 💡 조건

1.  문자열 `str` 이 표준 입력으로 주어진다.

2.  문자열을 시계방향으로 90도 돌린 형태, 즉 각 문자를 **한 줄에 하나씩** 출력한다.

3.  제한사항은 `1 ≤ str의 길이 ≤ 10` 이다.

4.  **문자열, 구현 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```text
abcde
```

#### 실행결과 1

```text
a
b
c
d
e
```

<br>

### ⌨️ 문제 풀이

1.  `str = input()` 으로 문자열을 입력받는다.

2.  `for i in str:` 로 문자열의 각 문자를 앞에서부터 하나씩 꺼내며 `print(i)` 로 줄바꿈과 함께 출력한다.

    ```py
    for i in str:
        print(i)
    ```

<br>

### 🖥 소스 코드

```py
str = input()
for i in str:
    print(i)
```

<br>

### 💾 느낀점

시계방향으로 90도 돌린다는 표현이 거창해 보이지만 결국 문자열의 각 문자를 세로로 한 줄씩 출력하는 문제였다. 파이썬 문자열은 바로 이터러블로 순회할 수 있어 코드가 매우 짧게 끝났다.
