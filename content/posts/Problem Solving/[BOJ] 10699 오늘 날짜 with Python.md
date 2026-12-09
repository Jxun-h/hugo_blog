---
author: ["Jxun-h"]
title: "[BOJ] 10699 오늘 날짜 with Python"
date: "2026-12-09 11:02:35+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "구현", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/10699" target="_blank">BOJ 10699 오늘 날짜</a>

<br>

### 💡 조건

1.  입력이 **없다.**

2.  **서울의 오늘 날짜**를 `YYYY-MM-DD` 형식으로 출력한다.

3.  **구현 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py

```

#### 실행결과 1

```py
2026-12-09
```

<br>

### ⌨️ 문제 풀이

1.  현재 시각은 `datetime` 모듈의 `now()` 로 얻는다.

2.  출력 형식이 정해져 있으므로 `strftime` 에 그대로 적어 준다.

    ```py
    print(datetime.datetime.now().strftime('%Y-%m-%d'))
    ```

3.  `%Y` 는 네 자리 연도, `%m` 과 `%d` 는 **0을 채운 두 자리** 월과 일이다.
    그래서 자릿수를 따로 맞출 필요가 없다.

4.  채점 서버의 시간대가 서울 기준이라 `now()` 를 그대로 써도 된다.

5.  제출하는 날짜마다 정답이 달라지는 문제라, 위 실행결과도 돌린 날의 날짜다.

<br>

### 🖥 소스 코드

```py
import datetime

print(datetime.datetime.now().strftime('%Y-%m-%d'))
```

<br>

### 💾 느낀점

답이 고정되어 있지 않고 **실행하는 순간에 정해지는** 드문 문제였다.
서식 문자열만 맞추면 되는데, 0을 채운 두 자리를 직접 만들지 않아도 된다는 점이 편했다.
