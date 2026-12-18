---
author: ["Jxun-h"]
title: "[Programmers] 문자열 내 p와 y의 개수 with Python"
date: "2026-12-18 15:10:30+09:00"
description: ""
summary: ""
tags: ["PS", "문자열", "구현", "프로그래머스"]
categories: ["Algorithm"]
series: ["Programmers"]
ShowToc: false
---

<br>

## 📌 <a href="https://school.programmers.co.kr/learn/courses/30/lessons/12916" target="_blank">Programmers 12916 문자열 내 p와 y의 개수</a>

<br>

### 💡 조건

1.  알파벳 대소문자로 이루어진 길이 50 이하의 문자열 `s`에서 `'p'`의 개수와 `'y'`의 개수를 비교하는 문제다.

2.  개수가 같으면 `True`, 다르면 `False`를 반환하며, `'p'`와 `'y'`가 모두 하나도 없으면 `True`를 반환한다.

3.  개수를 셀 때 **대문자와 소문자는 구별하지 않는다.**

4.  **문자열, 구현 유형의 문제**

<br>

### 🔖 예제 및 실행결과

| s | answer |
| --- | --- |
| "pPoooyY" | true |
| "Pyy" | false |

<br>

### ⌨️ 문제 풀이

1.  `'p'`와 `'y'`의 등장 횟수를 담을 리스트 `cnt = [0, 0]`을 초기화한다. (코드 상단의 `word = ["p", "y"]`는 선언만 되어 있고 실제 비교에는 리터럴을 사용한다.)

2.  `s.lower()`로 문자열을 모두 소문자로 바꾼 뒤 `list(s.lower())`의 각 문자 `st`를 순회하며 `'p'`면 `cnt[0]`, `'y'`면 `cnt[1]`을 1씩 증가시킨다.

    ```py
    for st in list(s.lower()):
        if "p" in st: cnt[0]+=1
        if "y" in st: cnt[1]+=1
    ```

3.  반복이 끝난 뒤 `cnt[0] != cnt[1]`이면 `False`, 같으면(둘 다 0인 경우 포함) `True`를 반환한다.

<br>

### 🖥 소스 코드

```py
def solution(s):
    cnt = [0,0]
    word = ["p", "y"]

    for st in list(s.lower()):
        if "p" in st: cnt[0]+=1
        if "y" in st: cnt[1]+=1


    if cnt[0] != cnt[1]:
        return False

    return True
```

<br>

### 💾 느낀점

소문자로 한 번에 통일해 두니 대소문자 구분 없이 개수를 세기 쉬웠다. 파이썬 문자열의 `count()` 메서드를 쓰면 반복문이나 쓰지 않는 `word` 변수 없이 한 줄로도 깔끔하게 줄일 수 있을 것 같다.
