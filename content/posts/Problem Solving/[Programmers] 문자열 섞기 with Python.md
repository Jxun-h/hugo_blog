---
author: ["Jxun-h"]
title: "[Programmers] 문자열 섞기 with Python"
date: "2026-12-18 15:00:50+09:00"
description: ""
summary: ""
tags: ["PS", "문자열", "구현", "프로그래머스"]
categories: ["Algorithm"]
series: ["Programmers"]
ShowToc: false
---

<br>

## 📌 <a href="https://school.programmers.co.kr/learn/courses/30/lessons/181942" target="_blank">Programmers 181942 문자열 섞기</a>

<br>

### 💡 조건

1.  길이가 같은 두 문자열 `str1` 과 `str2` 가 주어진다.

2.  두 문자열의 각 문자가 앞에서부터 서로 번갈아가면서 한 번씩 등장하는 새 문자열을 만들어 반환한다.

3.  제한사항은 `1 ≤ str1의 길이 = str2의 길이 ≤ 10` 이며 두 문자열은 알파벳 소문자로 이루어져 있다.

4.  **문자열, 구현 유형의 문제**

<br>

### 🔖 예제 및 실행결과

| str1 | str2 | result |
| --- | --- | --- |
| "aaaaa" | "bbbbb" | "ababababab" |

<br>

### ⌨️ 문제 풀이

1.  결과를 담을 빈 문자열 `answer` 를 초기화한다.

2.  두 문자열의 길이가 같으므로 `range(len(str1))` 으로 인덱스 `i` 를 순회하면서 `str1[i]` 와 `str2[i]` 를 순서대로 이어 `answer` 에 덧붙인다.

    ```py
    for i in range(len(str1)):
        answer += (str1[i] + str2[i])
    ```

3.  모든 인덱스를 순회한 뒤 `answer` 를 반환한다.

<br>

### 🖥 소스 코드

```py
def solution(str1, str2):
    answer = ''
    for i in range(len(str1)):
        answer += (str1[i] + str2[i])
    return answer
```

<br>

### 💾 느낀점

두 문자열의 길이가 같다는 조건 덕분에 같은 인덱스로 동시에 접근해 문자를 번갈아 붙일 수 있었다. 문자열 길이가 최대 10이라 단순 누적 방식으로도 충분히 깔끔하게 해결됐다.
