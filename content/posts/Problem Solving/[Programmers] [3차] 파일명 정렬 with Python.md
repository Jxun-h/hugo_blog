---
author: ["Jxun-h"]
title: "[Programmers] [3차] 파일명 정렬 with Python"
date: "2026-12-18 15:30:45+09:00"
description: ""
summary: ""
tags: ["PS", "문자열", "정렬", "프로그래머스"]
categories: ["Algorithm"]
series: ["Programmers"]
ShowToc: false
---

<br>

## 📌 <a href="https://school.programmers.co.kr/learn/courses/30/lessons/17686" target="_blank">Programmers 17686 [3차] 파일명 정렬</a>

<br>

### 💡 조건

1. 1,000개 이하의 파일명 문자열 배열 `files`(각 길이 100 이하)가 주어진다.
2. 각 파일명은 숫자가 아닌 `HEAD`, 1~5자리 연속 숫자인 `NUMBER`, 나머지 `TAIL` 세 부분으로 나뉜다.
3. 우선 `HEAD`를 대소문자 구분 없이 사전순으로 정렬하고, 같으면 `NUMBER`의 정수 값 순으로 정렬한다.
4. `HEAD`와 `NUMBER`가 모두 같으면 원래 입력에 주어진 순서를 유지(안정 정렬)해야 한다.
5. **문자열 / 정렬 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 실행결과 예시

| 파일명 | HEAD | NUMBER | TAIL |
| --- | --- | --- | --- |
| foo9.txt | foo | 9 | .txt |
| foo010bar020.zip | foo | 010 | bar020.zip |
| F-15 | F- | 15 | (빈 문자열) |

<br>

### ⌨️ 문제 풀이

1. 정규표현식 `re.match(r'([a-z-. ]+)(\d{,5})(.*)', fn)`을 이용해 소문자로 변환된 파일명을 `head`, `number`, `tail` 세 그룹으로 분리하는 `key_function`을 정의한다.
2. `key_function`은 정렬 기준인 `[head, int(number)]`를 반환한다.
3. `sorted(files, key=lambda x: key_function(x.lower()))`로 정렬한 결과를 반환한다. 파이썬의 `sorted`는 안정 정렬(Timsort)이므로 기준이 같을 때 원래 입력 순서가 자동으로 유지된다.

<br>

### 🖥 소스 코드

```py
import re

def solution(files):

    def key_function(fn):
        head,number,tail = re.match(r'([a-z-. ]+)(\d{,5})(.*)',fn).groups()
        return [head,int(number)]

    return sorted(files, key = lambda x: key_function(x.lower()))
```

<br>

### 💾 느낀점

파일명의 `HEAD`, `NUMBER`, `TAIL` 규칙이 명확해서 직접 인덱스를 나누는 대신 정규표현식으로 세 구간을 한 번에 추출했다.
소문자로 변환한 문자열을 키 함수에만 넘기고 원본 `files`는 건드리지 않아 원래 대소문자를 그대로 보존할 수 있었다.
파이썬 `sorted`가 안정 정렬을 보장한다는 점을 활용하니 동점 시 입력 순서 유지 조건도 별도 인덱스 없이 자연스럽게 충족됐다.
