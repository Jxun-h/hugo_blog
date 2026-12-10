---
author: ["Jxun-h"]
title: "[BOJ] 16170 오늘의 날짜는？ with Python"
date: "2026-12-10 09:40:00+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "구현", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/16170" target="_blank">BOJ 16170 오늘의 날짜는?</a>

<br>

### 💡 조건

1.  입력이 없다.

2.  **지금 시각을 UTC+0 기준**으로 보았을 때의 연도, 월, 일을 한 줄에 하나씩 출력한다.

3.  **구현 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py

```

#### 실행결과 1

```py
2026
12
10
```

<br>

### ⌨️ 문제 풀이

1.  날짜 계산을 직접 할 필요 없이 **표준 모듈이 돌려주는 현재 시각**을 쓰면 된다.

    ```py
    print(datetime.now().year)
    print(datetime.now().month)
    print(datetime.now().day)
    ```

2.  `datetime.now()` 는 실행 환경의 현지 시각을 돌려주므로, **채점 서버의 시각이 곧 답**이 된다.

3.  연·월·일을 각각 한 줄씩 출력해야 하므로 세 번 나눠 찍었다.

4.  실행하는 날에 따라 출력이 달라지는 문제라, 아래 「실행결과」 도 예제와 다른 날짜가 찍혀 있다.

5.  `datetime.now()` 를 세 번 부르면 그 사이에 날짜가 바뀔 수 있지만, 자정을 정확히 지나는 순간이 아니면 같은 값이 나온다.

<br>

### 🖥 소스 코드

```py
from datetime import datetime

print(datetime.now().year)
print(datetime.now().month)
print(datetime.now().day)
```

<br>

### 💾 느낀점

답이 실행 시점에 따라 달라지는 문제는 처음이라, 예제와 결과가 다른 것이 정상이라는 점이 낯설었다.
시각을 직접 계산하지 않고 모듈에 맡기면 되는 문제라 코드는 세 줄로 끝났다.
