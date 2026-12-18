---
author: ["Jxun-h"]
title: "[Programmers] [1차] 비밀지도 with Python"
date: "2026-12-18 15:20:30+09:00"
description: ""
summary: ""
tags: ["PS", "구현", "비트마스킹", "프로그래머스"]
categories: ["Algorithm"]
series: ["Programmers"]
ShowToc: false
---

<br>

## 📌 <a href="https://school.programmers.co.kr/learn/courses/30/lessons/17681" target="_blank">Programmers 17681 [1차] 비밀지도</a>

<br>

### 💡 조건

1. 한 변의 길이 `n`(`1 <= n <= 16`)과 길이 `n`인 두 정수 배열 `arr1`, `arr2`가 주어진다.
2. 각 정수를 길이 `n`의 이진수로 변환했을 때 `1`은 벽(`#`), `0`은 공백(` `)을 뜻한다.
3. 두 지도 중 하나라도 벽인 칸은 `#`, 둘 다 공백인 칸은 ` `으로 합친 문자열 배열을 반환한다.
4. **구현, 비트마스킹 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 실행결과 예시

| 매개변수 | 값 |
| --- | --- |
| n | 6 |
| arr1 | [46, 33, 33 ,22, 31, 50] |
| arr2 | [27 ,56, 19, 14, 14, 10] |
| 출력 | ["######", "###  #", "##  ##", " #### ", " #####", "### # "] |

<br>

### ⌨️ 문제 풀이

1. `zip(arr1, arr2)`로 같은 행의 두 정수를 꺼내 `bin(i)[2:]`, `bin(j)[2:]`로 이진수 문자열 `c`, `s`를 구한다.
2. 길이가 `n`보다 짧으면 앞쪽에 `'0' * (n - len(...))`을 채워 자릿수를 맞추고, `'1'`을 `'#'`으로 치환해 문자 리스트 형태로 `_1map`, `_2map`에 저장한다.
3. 이중 반복문으로 모든 `(i, j)` 칸을 순회하며 `_1map[i][j] != '0' or _2map[i][j] != '0'`이면 `st += '#'`, 아니면 `st += ' '`을 붙여 행 문자열을 만들고 `answer`에 담아 반환한다.

<br>

### 🖥 소스 코드

```py
def solution(n, arr1, arr2):
    answer = []
    _1map = []
    _2map = []

    for i, j in zip(arr1, arr2):
        c = bin(i)[2:]
        s = bin(j)[2:]

        if len(c) < n:
            _1map.append(list(('0' * (n - len(c)) + c).replace('1', '#')))
        else:
            _1map.append(list(c.replace('1', '#')))

        if len(s) < n:
            _2map.append(list(('0' * (n - len(s)) + s).replace('1', '#')))
        else:
            _2map.append(list(s.replace('1', '#')))

    for i in range(n):
        st = ''
        for j in range(n):
            if _1map[i][j] != '0' or _2map[i][j] != '0':
                st += '#'
            else:
                st += ' '

        answer.append(st)

    return answer
```

<br>

### 💾 느낀점

두 배열을 각각 2차원 격자로 복원한 뒤 칸마다 비교해 전체 지도를 만드는 방식으로 구현했다.
비트 OR 연산(`i | j`)과 `zfill(n)`을 활용하면 두 지도를 따로 펼치지 않고도 훨씬 짧게 풀이할 수 있을 것 같다.
