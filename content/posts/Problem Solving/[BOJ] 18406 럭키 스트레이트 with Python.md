---
author: ["Jxun-h"]
title: "[BOJ] 18406 럭키 스트레이트 with Python"
date: "2026-12-09 10:42:15+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "문자열", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/18406" target="_blank">BOJ 18406 럭키 스트레이트</a>

<br>

### 💡 조건

1.  점수 N을 **자릿수 기준으로 반으로 나눈다.**

2.  왼쪽 부분의 자릿수 합과 오른쪽 부분의 자릿수 합이 **같으면 `LUCKY`**, 다르면 `READY` 를 출력한다.

3.  N의 자릿수는 **항상 짝수**다.

4.  10 ≤ N ≤ 99,999,999 이다.

5.  **문자열 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
123402
```

#### 실행결과 1

```py
LUCKY
```

#### 예제 2

```py
7755
```

#### 실행결과 2

```py
READY
```

<br>

### ⌨️ 문제 풀이

1.  자릿수를 다루므로 입력을 **문자열로 받는다.**

2.  길이의 절반을 기준으로 앞뒤를 나눈다.
    자릿수가 항상 짝수라 나누어떨어지는 걱정이 없다.

    ```py
    num1, num2 = list(map(int, string[:len(string)//2])), list(map(int, string[len(string)//2:]))
    ```

3.  `map(int, 문자열)` 은 글자 하나씩을 정수로 바꿔 준다.
    따로 쪼갤 필요가 없다.

4.  두 리스트의 합을 비교해 결과를 출력한다.

    ```py
    if sum(num1) == sum(num2):
        print("LUCKY")
    ```

5.  수로 받았다면 10으로 나눠 가며 자릿수를 떼어 내야 했을 것이다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

string = stdin.readline().rstrip()
num1, num2 = list(map(int, string[:len(string)//2])), list(map(int, string[len(string)//2:]))

if sum(num1) == sum(num2):
    print("LUCKY")

else:
    print("READY")
```

<br>

### 💾 느낀점

문자열로 받으면 "반으로 나누기"가 슬라이싱 한 번, "자릿수 합"이 `sum` 한 번으로 끝난다.
자릿수가 짝수라는 조건이 경계 처리를 통째로 없애 줘서, 조건을 먼저 읽어 두길 잘했다고 생각했다.
