---
author: ["Jxun-h"]
title: "[BOJ] 1427 소트인사이드 with Python"
date: "2026-12-09 08:36:00+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "정렬", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/1427" target="_blank">BOJ 1427 소트인사이드</a>

<br>

### 💡 조건

1.  수 N이 주어지면 그 수의 **각 자리수를 내림차순으로 정렬**해 출력한다.

2.  N은 1,000,000,000 이하의 자연수이다.

3.  **정렬 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
2143
```

#### 실행결과 1

```py
4321
```

#### 예제 2

```py
999998999
```

#### 실행결과 2

```py
999999998
```

#### 예제 3

```py
61423
```

#### 실행결과 3

```py
64321
```

#### 예제 4

```py
500613009
```

#### 실행결과 4

```py
965310000
```

<br>

### ⌨️ 문제 풀이

1.  수를 수로 다루면 자리를 떼어내는 일이 번거롭다.
    **문자열로 바꾸면** 각 자리가 그대로 문자 하나가 된다.

2.  `sorted(..., reverse=True)` 로 내림차순 정렬한다.

    ```py
    num = sorted(list(str(int(ipt()))), reverse=True)
    ```

3.  정렬한 문자들을 이어 붙이고 `int` 로 바꿔 출력한다.

4.  내림차순이라 0은 전부 뒤로 가기 때문에 앞자리가 0이 될 일은 없다.
    예제의 `500613009` 는 `965310000` 이 된다.

<br>

### 🖥 소스 코드

```py
import sys

# input() 함수보다 좀 더 빠름
ipt = sys.stdin.readline

num = sorted(list(str(int(ipt()))), reverse=True)

result = ''
for step in num:
    result += step

print(int(result))
```

<br>

### 💾 느낀점

"수를 문자열로 본다"는 전환 하나로 끝나는 문제였다.
자리수를 다루는 문제에서 가장 먼저 떠올릴 수법인 것 같다.
