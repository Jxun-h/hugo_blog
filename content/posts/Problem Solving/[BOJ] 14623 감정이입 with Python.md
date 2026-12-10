---
author: ["Jxun-h"]
title: "[BOJ] 14623 감정이입 with Python"
date: "2026-12-10 09:10:30+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "구현", "수학", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/14623" target="_blank">BOJ 14623 감정이입</a>

<br>

### 💡 조건

1.  이진수 B1과 B2가 한 줄에 하나씩 주어진다. 길이는 1 이상 30 이하이고 항상 1로 시작한다.

2.  두 수의 **곱을 이진수로** 출력한다.

3.  출력하는 이진수 앞에 **불필요한 0이 붙으면 안 된다.**

4.  **구현, 수학 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
1010
11
```

#### 실행결과 1

```py
11110
```

#### 예제 2

```py
1000
100
```

#### 실행결과 2

```py
100000
```

<br>

### ⌨️ 문제 풀이

1.  직접 자리올림을 처리하지 않고 **10진수로 바꿔 곱한 뒤 다시 이진수로** 되돌리면 한 줄이면 된다.

2.  `int(문자열, 2)` 로 두 수를 읽어 곱하고, `bin` 으로 다시 이진수 문자열을 얻는다.

    ```py
    print(bin((int(stdin.readline().rstrip(), 2) * int(stdin.readline().rstrip(), 2)))[2:])
    ```

3.  `bin` 의 결과 앞에 붙는 `0b` 를 잘라 내면 그대로 답이 된다.

4.  `bin` 은 앞에 0을 붙이지 않으므로 "불필요한 0이 붙으면 안 된다"는 조건이 저절로 지켜진다.

5.  길이가 30까지라 곱이 60비트 가까이 되지만, 파이썬 정수는 자릿수 제한이 없어 그대로 다룰 수 있다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

print(bin((int(stdin.readline().rstrip(), 2) * int(stdin.readline().rstrip(), 2)))[2:])
```

<br>

### 💾 느낀점

문제의 배경은 ALU 이야기였지만, 결국 진법 변환 함수 두 개로 끝나는 문제였다.
다른 언어였다면 자료형 범위를 먼저 확인했을 자리라는 점만 기억해 두면 될 것 같다.
