---
author: ["Jxun-h"]
title: "[Programmers] 문자열 반복해서 출력하기 with Python"
date: "2026-12-18 15:01:30+09:00"
description: ""
summary: ""
tags: ["PS", "문자열", "구현", "프로그래머스"]
categories: ["Algorithm"]
series: ["Programmers"]
ShowToc: false
---

<br>

## 📌 <a href="https://school.programmers.co.kr/learn/courses/30/lessons/181950" target="_blank">Programmers 181950 문자열 반복해서 출력하기</a>

<br>

### 💡 조건

1.  문자열 `str` 과 정수 `n` 이 공백으로 구분되어 표준 입력으로 주어진다.

2.  `str` 이 `n` 번 반복된 문자열을 만들어 출력한다.

3.  제한사항은 `1 ≤ str의 길이 ≤ 10`, `1 ≤ n ≤ 5` 이다.

4.  **문자열, 구현 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```text
string 5
```

#### 실행결과 1

```text
stringstringstringstringstring
```

<br>

### ⌨️ 문제 풀이

1.  `input().strip().split(' ')` 으로 공백 기준 분리된 두 값을 `a`, `b` 에 저장한다.

2.  반복 횟수로 사용할 `b` 를 `int(b)` 로 정수 변환한다.

3.  문자열 반복 연산자 `*` 를 사용해 `print(a * b)` 로 결과를 출력한다.

    ```py
    a, b = input().strip().split(' ')
    b = int(b)
    print(a * b)
    ```

<br>

### 🖥 소스 코드

```py
a, b = input().strip().split(' ')
b = int(b)
print(a * b)
```

<br>

### 💾 느낀점

한 줄에 문자열과 정수가 섞여 들어오므로 두 번째 값만 정수로 형변환한 뒤 `*` 연산자로 반복 출력했다. 파이썬에서는 문자열 반복이 연산자 하나로 바로 처리되어 코드가 아주 간결해지는 것 같다.
