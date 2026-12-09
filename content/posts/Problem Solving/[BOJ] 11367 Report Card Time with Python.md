---
author: ["Jxun-h"]
title: "[BOJ] 11367 Report Card Time with Python"
date: "2026-12-09 10:30:30+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "문자열", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/11367" target="_blank">BOJ 11367 Report Card Time</a>

<br>

### 💡 조건

1.  학생의 이름과 **점수**가 주어지면 **학점**을 매겨 출력한다.

2.  기준은 A+ 97-100, A 90-96, B+ 87-89, B 80-86, C+ 77-79, C 70-76,
    D+ 67-69, D 60-66, F 0-59 이다.

3.  첫 줄에 학생 수 n이 주어지고, 각 줄에 `이름 점수` 형태로 주어진다.

4.  이름과 학점을 한 줄에 하나씩 출력한다.

5.  **문자열 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
5
Bilbo 13
Sam 90
Pippin 78
Frodo 97
Merry 70
```

#### 실행결과 1

```py
Bilbo F
Sam A
Pippin C+
Frodo A+
Merry C
```

<br>

### ⌨️ 문제 풀이

1.  구간이 아홉 개뿐이라 **위에서부터 차례로 걸러 내는** 조건문이 가장 알아보기 쉽다.

2.  각 구간을 `97 <= g <= 100` 처럼 양쪽을 한 번에 적었다.
    파이썬은 이런 연쇄 비교를 그대로 지원해서 `and` 를 쓸 필요가 없다.

    ```py
    if 97 <= g <= 100:
        res = 'A+'
    elif 90 <= g <= 96:
        res = 'A'
    ```

3.  판정을 `check()` 함수로 떼어 두면 입력을 읽는 부분과 섞이지 않는다.

4.  입력은 이름과 점수가 공백으로 구분돼 있으므로 `split()` 으로 둘로 나눈다.
    점수만 `int` 로 바꿔 넘긴다.

    ```py
    name, grade = stdin.readline().rstrip().split()
    ```

5.  출력은 이름과 학점을 함께 넘기면 공백으로 구분돼 나온다.

<br>

### 🖥 소스 코드

```py
from sys import stdin


def check(g):
    res = ''
    if 97 <= g <= 100:
        res = 'A+'
    elif 90 <= g <= 96:
        res = 'A'
    elif 87 <= g <= 89:
        res = 'B+'
    elif 80 <= g <= 86:
        res = 'B'
    elif 77 <= g <= 79:
        res = 'C+'
    elif 70 <= g <= 76:
        res = 'C'
    elif 67 <= g <= 69:
        res = 'D+'
    elif 60 <= g <= 66:
        res = 'D'
    elif 0 <= g <= 59:
        res = 'F'

    return res


for _ in range(int(stdin.readline())):
    name, grade = stdin.readline().rstrip().split()
    ans = check(int(grade))
    print(name, ans)
```

<br>

### 💾 느낀점

구간이 많아도 결국은 조건문을 순서대로 늘어놓는 일이라, 표를 그대로 옮기는 기분이었다.
연쇄 비교 덕분에 조건이 표의 범위 표기와 거의 같은 모양으로 적혀서 대조하기 편했다.
