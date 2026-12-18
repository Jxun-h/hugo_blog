---
author: ["Jxun-h"]
title: "[Programmers] a와 b 출력하기 with Python"
date: "2026-12-18 15:01:35+09:00"
description: ""
summary: ""
tags: ["PS", "구현", "입출력", "프로그래머스"]
categories: ["Algorithm"]
series: ["Programmers"]
ShowToc: false
---

<br>

## 📌 <a href="https://school.programmers.co.kr/learn/courses/30/lessons/181951" target="_blank">Programmers 181951 a와 b 출력하기</a>

<br>

### 💡 조건

1.  정수 `a` 와 `b` 가 공백으로 구분되어 표준 입력으로 주어진다.

2.  첫째 줄에 `a = <값>`, 둘째 줄에 `b = <값>` 형식으로 출력한다.

3.  제한사항은 `-100,000 ≤ a, b ≤ 100,000` 이다.

4.  **구현, 입출력 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```text
4 5
```

#### 실행결과 1

```text
a = 4
b = 5
```

<br>

### ⌨️ 문제 풀이

1.  `map(int, input().strip().split(' '))` 으로 두 정수를 입력받아 `a`, `b` 에 저장한다.

2.  `print` 에 쉼표(`,`)로 인자를 넘기면 사이에 공백이 자동으로 들어가므로 `"a ="` 와 `a`, `"b ="` 와 `b` 를 각각 한 줄씩 출력한다.

    ```py
    print("a =",a)
    print("b =",b)
    ```

<br>

### 🖥 소스 코드

```py
a, b = map(int, input().strip().split(' '))
print("a =",a)
print("b =",b)
```

<br>

### 💾 느낀점

두 정수를 받아 지정된 형식대로 두 줄에 걸쳐 출력하는 기초 문제였다. `print` 의 기본 구분자가 공백이라는 점을 활용하면 포매팅 문자열 없이도 원하는 출력 형태를 바로 만들 수 있었다.
