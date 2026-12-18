---
author: ["Jxun-h"]
title: "[Programmers] 홀짝 구분하기 with Python"
date: "2026-12-18 15:01:00+09:00"
description: ""
summary: ""
tags: ["PS", "구현", "조건문", "프로그래머스"]
categories: ["Algorithm"]
series: ["Programmers"]
ShowToc: false
---

<br>

## 📌 <a href="https://school.programmers.co.kr/learn/courses/30/lessons/181944" target="_blank">Programmers 181944 홀짝 구분하기</a>

<br>

### 💡 조건

1.  자연수 `n` 이 표준 입력으로 주어진다.

2.  `n` 이 짝수이면 `"n is even"` 을, 홀수이면 `"n is odd"` 를 출력한다.

3.  제한사항은 `1 ≤ n ≤ 1,000` 이다.

4.  **구현, 조건문 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```text
100
```

#### 실행결과 1

```text
100 is even
```

#### 예제 2

```text
1
```

#### 실행결과 2

```text
1 is odd
```

<br>

### ⌨️ 문제 풀이

1.  `input()` 으로 입력받은 문자열을 `int()` 로 정수 변환해 `a` 에 저장한다.

2.  `a % 2 == 0` 으로 짝수 여부를 확인해 참이면 `"{} is even".format(a)`, 거짓이면 `"{} is odd".format(a)` 를 출력한다.

    ```py
    if a % 2 == 0:
        print("{} is even".format(a))
    else:
        print("{} is odd".format(a))
    ```

<br>

### 🖥 소스 코드

```py
a = int(input())
if a % 2 == 0:
    print("{} is even".format(a))
else:
    print("{} is odd".format(a))
```

<br>

### 💾 느낀점

입력을 정수로 받아 2로 나눈 나머지만 확인하면 되는 기초 입출력·조건문 문제였다. 출력 형식을 `format` 으로 맞추니 지정된 문구대로 깔끔하게 출력됐다.
