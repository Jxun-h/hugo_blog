---
author: ["Jxun-h"]
title: "[Programmers] 대소문자 바꿔서 출력하기 with Python"
date: "2026-12-18 15:01:25+09:00"
description: ""
summary: ""
tags: ["PS", "문자열", "구현", "프로그래머스"]
categories: ["Algorithm"]
series: ["Programmers"]
ShowToc: false
---

<br>

## 📌 <a href="https://school.programmers.co.kr/learn/courses/30/lessons/181949" target="_blank">Programmers 181949 대소문자 바꿔서 출력하기</a>

<br>

### 💡 조건

1.  영어 알파벳으로 이루어진 문자열 `str` 이 표준 입력으로 주어진다.

2.  각 알파벳에 대해 대문자는 소문자로, 소문자는 대문자로 변환해서 출력한다.

3.  제한사항은 `1 ≤ str의 길이 ≤ 20` 이며 `str` 은 알파벳으로만 이루어져 있다.

4.  **문자열, 구현 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```text
aBcDeFg
```

#### 실행결과 1

```text
AbCdEfG
```

<br>

### ⌨️ 문제 풀이

1.  `str = input()` 으로 문자열을 입력받은 뒤 `for i in str:` 로 한 글자씩 순회한다.

2.  `i.islower()` 가 참이면 소문자이므로 `i.upper()` 를 줄바꿈 없이(`end=""`) 출력하고 `continue` 로 다음 문자로 넘어간다.

3.  소문자가 아닌 경우(대문자)에는 `i.lower()` 를 마찬가지로 `end=""` 로 출력한다.

    ```py
    for i in str:
        if i.islower():
            print(i.upper(), end="")
            continue
        print(i.lower(), end="")
    ```

<br>

### 🖥 소스 코드

```py
str = input()
for i in str:
    if i.islower():
        print(i.upper(), end="")
        continue
    print(i.lower(), end="")
```

<br>

### 💾 느낀점

문자마다 `islower()` 로 대소문자를 판별하고 `upper()` 와 `lower()` 로 바꿔 `end=""` 로 이어 출력했다. 나중에 알고 보니 파이썬 문자열에는 대소문자를 한 번에 뒤집어 주는 `swapcase()` 메서드도 있어서 다음에는 그쪽도 떠올려 볼 것 같다.
