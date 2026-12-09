---
author: ["Jxun-h"]
title: "[BOJ] 10825 국영수 with Python"
date: "2026-12-09 08:54:00+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "정렬", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/10825" target="_blank">BOJ 10825 국영수</a>

<br>

### 💡 조건

1.  학생의 이름과 국어·영어·수학 점수가 주어진다. 정렬 기준은 네 가지다.

2.  **국어 내림차순 → 영어 오름차순 → 수학 내림차순 → 이름 오름차순**

3.  정렬한 뒤 이름만 한 줄씩 출력한다.

4.  N은 100,000 이하, 점수는 1~100, 이름은 10자 이하이다.

5.  **정렬 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
12
Junkyu 50 60 100
Sangkeun 80 60 50
Sunyoung 80 70 100
Soong 50 60 90
Haebin 50 60 100
Kangsoo 60 80 100
Donghyuk 80 60 100
Sei 70 70 70
Wonseob 70 70 90
Sanghyun 70 70 80
nsj 80 80 80
Taewhan 50 60 90
```

#### 실행결과 1

```py
Donghyuk
Sangkeun
Sunyoung
nsj
Wonseob
Sanghyun
Sei
Kangsoo
Haebin
Junkyu
Soong
Taewhan
```

<br>

### ⌨️ 문제 풀이

1.  기준이 네 개인데 **오름차순과 내림차순이 섞여** 있다.
    숫자는 **음수를 붙이면** 비교 방향이 뒤집히므로 한 번의 정렬로 처리할 수 있다.

    ```py
    arr.sort(key=lambda x: (-x[1], x[2], -x[3], x[0]))
    ```

2.  이름은 문자열이라 음수를 붙일 수 없다.
    다행히 이름은 오름차순이라 그대로 두면 된다.

3.  대문자가 소문자보다 아스키 코드가 작다는 단서는 **파이썬 기본 문자열 비교와 같다.**
    따로 처리할 것이 없다.

4.  점수를 `int` 로 바꿔 두는 것은 잊지 말아야 한다.
    문자열로 두면 `100` 이 `20` 보다 작게 비교된다.

    ```py
    data[1:] = map(int, data[1:])
    ```

<br>

### 🖥 소스 코드

```py
from sys import stdin

arr = []

for _ in range(int(stdin.readline())):
    data = list(stdin.readline().split())
    data[1:] = map(int, data[1:])
    arr.append(data)

arr.sort(key=lambda x: (-x[1], x[2], -x[3], x[0]))

for i in arr:
    print(i[0])
```

<br>

### 💾 느낀점

정렬 기준이 섞여 있을 때 음수로 뒤집는 수법을 확실히 익히게 되는 문제였다.
문자열 기준은 뒤집을 수 없다는 점도 같이 기억해 둘 만하다.
