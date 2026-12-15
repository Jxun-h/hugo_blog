---
author: ["Jxun-h"]
title: "[BOJ] 20232 Archivist with Python"
date: "2026-12-16 08:55:10+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "구현", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/20232" target="_blank">BOJ 20232 Archivist</a>

<br>

### 💡 조건

1.  대회 **우승 대학 목록**이 문제 지문에 연도별로 적혀 있다.

2.  연도가 주어지면 그 해의 **우승자**를 출력한다.

3.  **구현 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
2006
```

#### 실행결과 1

```py
PetrSU, ITMO
```

#### 예제 2

```py
2019
```

#### 실행결과 2

```py
ITMO
```

#### 예제 3

```py
2018
```

#### 실행결과 3

```py
SPbSU
```

#### 예제 4

```py
2003
```

#### 실행결과 4

```py
ITMO
```

<br>

### ⌨️ 문제 풀이

1.  답이 지문에 표로 적혀 있으므로, 그 표를 **딕셔너리로 옮기면** 된다.

    ```py
    d = {1995: 'ITMO', 1996: 'SPbSU', ...}
    print(d[int(input())])
    ```

2.  연도를 키로 두면 조회가 한 줄이다.

3.  2006년처럼 **공동 우승**이라 값에 쉼표가 들어가는 해가 있다.
    문자열을 그대로 옮겨야 한다.

4.  리스트에 담고 `연도 - 1995` 로 접근해도 되지만, 딕셔너리가 의도가 분명하다.

5.  자료를 정확히 옮기는 것이 풀이의 전부인 문제다.

<br>

### 🖥 소스 코드

```py
d = {1995: 'ITMO', 1996: 'SPbSU', 1997: 'SPbSU', 1998: 'ITMO', 1999: 'ITMO', 2000: 'SPbSU', 2001: 'ITMO', 2002: 'ITMO',
     2003: 'ITMO', 2004: 'ITMO', 2005: 'ITMO', 2006: 'PetrSU, ITMO', 2007: 'SPbSU', 2008: 'SPbSU', 2009: 'ITMO',
     2010: 'ITMO', 2011: 'ITMO', 2012: 'ITMO', 2013: 'SPbSU', 2014: 'ITMO', 2015: 'ITMO', 2016: 'ITMO', 2017: 'ITMO',
     2018: 'SPbSU', 2019: 'ITMO'}

print(d[int(input())])
```

<br>

### 💾 느낀점

지문의 표를 코드로 옮기는 문제라, 오타 없이 적는 것이 유일한 난관이었다.
공동 우승처럼 형태가 다른 값이 하나 섞여 있어서 눈으로 한 번 더 확인했다.
