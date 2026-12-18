---
author: ["Jxun-h"]
title: "[Programmers] 문자열 붙여서 출력하기 with Python"
date: "2026-12-18 15:01:10+09:00"
description: ""
summary: ""
tags: ["PS", "문자열", "구현", "프로그래머스"]
categories: ["Algorithm"]
series: ["Programmers"]
ShowToc: false
---

<br>

## 📌 <a href="https://school.programmers.co.kr/learn/courses/30/lessons/181946" target="_blank">Programmers 181946 문자열 붙여서 출력하기</a>

<br>

### 💡 조건

1.  두 개의 문자열 `str1`, `str2` 가 공백으로 구분되어 표준 입력으로 주어진다.

2.  `str1` 과 `str2` 를 공백 없이 이어 붙여서 출력한다.

3.  제한사항은 `1 ≤ str1, str2의 길이 ≤ 10` 이다.

4.  **문자열, 구현 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```text
apple pen
```

#### 실행결과 1

```text
applepen
```

#### 예제 2

```text
Hello World!
```

#### 실행결과 2

```text
HelloWorld!
```

<br>

### ⌨️ 문제 풀이

1.  `input().strip().split(' ')` 으로 공백 기준 분리된 두 문자열을 `str1`, `str2` 에 각각 저장한다.

2.  `print(str1+str2)` 로 두 문자열을 이어 붙여 출력한다.

    ```py
    str1, str2 = input().strip().split(' ')
    print(str1+str2)
    ```

<br>

### 🖥 소스 코드

```py
str1, str2 = input().strip().split(' ')
print(str1+str2)
```

<br>

### 💾 느낀점

공백으로 나뉜 입력을 `split` 으로 분리한 뒤 `+` 연산자로 바로 붙여서 출력하면 되는 간단한 문제였다. `print(str1, str2, sep='')` 도 가능하지만 문자열 덧셈이 가장 직관적인 것 같다.
