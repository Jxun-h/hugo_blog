---
author: ["Jxun-h"]
title: "[Programmers] [1차] 뉴스 클러스터링 with Python"
date: "2026-12-18 15:30:20+09:00"
description: ""
summary: ""
tags: ["PS", "문자열", "구현", "프로그래머스"]
categories: ["Algorithm"]
series: ["Programmers"]
ShowToc: false
---

<br>

## 📌 <a href="https://school.programmers.co.kr/learn/courses/30/lessons/17677" target="_blank">Programmers 17677 [1차] 뉴스 클러스터링</a>

<br>

### 💡 조건

1. 길이 2 이상 1,000 이하인 두 문자열 `str1`, `str2`가 주어진다.
2. 각 문자열을 두 글자씩 끊어 다중집합을 만들며, 영문자 쌍만 유효하고 대소문자는 구분하지 않는다.
3. 두 다중집합의 교집합 크기를 합집합 크기로 나눈 자카드 유사도에 `65536`을 곱해 소수점 아래를 버린 정수부를 반환한다.
4. 두 다중집합이 모두 공집합이면 유사도를 `1`로 정의해 `65536`을 반환한다.
5. **문자열 / 구현 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 실행결과 예시

| str1 | str2 | answer |
| --- | --- | --- |
| FRANCE | french | 16384 |
| handshake | shake hands | 65536 |
| aa1+aa2 | AAAA12 | 43690 |
| E=M*C^2 | e=m*c^2 | 65536 |

<br>

### ⌨️ 문제 풀이

1. 대소문자 구분을 없애기 위해 `str1`, `str2`를 모두 `.upper()`로 변환한다.
2. 각 문자열에서 길이 2인 부분 문자열을 순회하며 `.isalpha()`가 참인 영문자 쌍만 `s1_list`, `s2_list`에 추가한다.
3. 두 리스트 길이의 합 `total`이 `0`이면 둘 다 공집합이므로 `65536`을 바로 반환한다.
4. `s2_list`의 각 원소 `i`가 `s1_list`에 존재하면 `intersect`를 1 증가시키고, 중복 개수를 맞추기 위해 `s1_list.remove(i)`로 하나씩 제거한다.
5. 합집합 크기는 `total - intersect`이므로 `int((intersect / (total - intersect)) * 65536)`을 반환한다.

<br>

### 🖥 소스 코드

```py
def solution(str1, str2):
    str1 = str1.upper()
    str2 = str2.upper()

    n = len(str1)
    m = len(str2)

    s1_list, s2_list = [], []

    for i in range(n - 1):
        if str1[i:i + 2].isalpha():
            s1_list.append(str1[i:i + 2])

    for j in range(m - 1):
        if str2[j:j + 2].isalpha():
            s2_list.append(str2[j:j + 2])

    total = len(s1_list) + len(s2_list)
    intersect = 0
    if total == 0:
        return 65536

    for i in s2_list:
        if i in s1_list:
            intersect += 1
            s1_list.remove(i)

    return int((intersect / (total - intersect)) * 65536)
```

<br>

### 💾 느낀점

일반 집합이 아니라 원소 중복을 허용하는 다중집합이기 때문에 `set`으로 바로 처리하지 않고 리스트에서 일치하는 원소를 하나씩 `remove`하며 교집합 개수를 셌다.
합집합 크기를 `len(s1_list) + len(s2_list) - intersect`로 계산하니 별도로 합집합을 구성할 필요가 없어 간결했다.
공집합 예외 처리와 `isalpha()` 필터링 조건을 빠뜨리지 않는 것이 핵심이었다.
