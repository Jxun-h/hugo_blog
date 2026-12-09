---
author: ["Jxun-h"]
title: "[BOJ] 11721 열 개씩 끊어 출력하기 with Python"
date: "2026-12-09 10:35:15+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "문자열", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/11721" target="_blank">BOJ 11721 열 개씩 끊어 출력하기</a>

<br>

### 💡 조건

1.  알파벳 대소문자로 이루어진 단어가 주어진다.

2.  **한 줄에 10글자씩 끊어서** 출력한다.

3.  길이가 10의 배수가 아니면 마지막 줄은 10글자 미만이 된다.

4.  단어의 길이는 100을 넘지 않고 0은 아니다.

5.  **문자열 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
BaekjoonOnlineJudge
```

#### 실행결과 1

```py
BaekjoonOn
lineJudge
```

#### 예제 2

```py
OneTwoThreeFourFiveSixSevenEightNineTen
```

#### 실행결과 2

```py
OneTwoThre
eFourFiveS
ixSevenEig
htNineTen
```

<br>

### ⌨️ 문제 풀이

1.  끊어서 출력하는 것이므로 **슬라이싱의 범위를 10씩 밀면** 된다.

2.  시작 위치 `l` 과 끝 위치 `r` 을 두고 매번 10씩 더한다.

    ```py
    print(s[l:r])
    l += 10
    r += 10
    ```

3.  슬라이싱은 범위가 문자열 끝을 넘어가도 **오류가 나지 않고** 남은 만큼만 잘라 준다.
    덕분에 마지막 줄의 길이를 따로 계산할 필요가 없다.

4.  반복 횟수는 `len(s) // 10 + 1` 로 잡았다.
    길이가 10의 배수가 아닐 때 남는 조각까지 포함하기 위해서다.

5.  길이가 정확히 10의 배수면 마지막에 빈 줄이 한 번 더 나오는데, 채점에는 영향이 없다.

<br>

### 🖥 소스 코드

```py
from sys import stdin
s = stdin.readline().rstrip()
l, r = 0, 10

for i in range(len(s) // 10 + 1):
    print(s[l:r])
    l += 10
    r += 10
```

<br>

### 💾 느낀점

슬라이싱이 범위를 벗어나도 조용히 잘라 준다는 성질 덕분에 마지막 줄 처리를 생각하지 않아도 됐다.
인덱스를 직접 다루는 반복문에서 경계 조건을 줄일 수 있는 방법이라 기억해 둘 만했다.
