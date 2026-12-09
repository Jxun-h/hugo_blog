---
author: ["Jxun-h"]
title: "[BOJ] 5026 박사 과정 with Python"
date: "2026-12-09 10:11:00+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "문자열", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/5026" target="_blank">BOJ 5026 박사 과정</a>

<br>

### 💡 조건

1.  문제지에는 `a+b` 형식의 덧셈 문제와 `P=NP` 한 가지가 섞여 있다.

2.  덧셈 문제면 **계산 결과**를, `P=NP` 면 `skipped` 를 출력한다.

3.  문제의 개수 N은 1000 이하이고 a와 b는 0 이상 1000 이하의 정수다.

4.  **문자열 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
4
2+2
1+2
P=NP
0+0
```

#### 실행결과 1

```py
4
3
skipped
0
```

<br>

### ⌨️ 문제 풀이

1.  두 종류를 구분하는 기준이 필요한데, **`=` 가 들어 있는지**만 보면 된다.
    덧셈 문제에는 등호가 나오지 않기 때문이다.

    ```py
    if '=' in data:
        print('skipped')
    ```

2.  덧셈 문제는 `a+b` 라는 문자열이 그대로 파이썬 수식이다.
    그래서 `+` 를 기준으로 쪼개 정수로 바꾸는 대신 `eval` 에 그대로 넘긴다.

    ```py
    print(eval(data))
    ```

3.  `rstrip()` 으로 개행을 떼지 않으면 수식 뒤에 개행이 붙어 들어간다.

4.  문제 수만큼 반복하며 한 줄씩 처리하면 끝난다.

<br>

### 🖥 소스 코드

```py
from sys import stdin
for _ in range(int(stdin.readline())):
    data = stdin.readline().rstrip()
    if '=' in data:
        print('skipped')
    else:
        print(eval(data))
```

<br>

### 💾 느낀점

입력 형식이 그대로 파이썬 수식이라 계산 부분은 손댈 것이 없었다.
구분 조건을 "덧셈인가"가 아니라 "등호가 있는가"로 잡으니 조건문도 하나로 줄었다.
