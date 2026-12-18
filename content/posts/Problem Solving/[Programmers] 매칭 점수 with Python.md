---
author: ["Jxun-h"]
title: "[Programmers] 매칭 점수 with Python"
date: "2026-12-18 15:40:20+09:00"
description: ""
summary: ""
tags: ["PS", "문자열", "정규표현식", "프로그래머스"]
categories: ["Algorithm"]
series: ["Programmers"]
ShowToc: false
---

<br>

## 📌 <a href="https://school.programmers.co.kr/learn/courses/30/lessons/42893" target="_blank">Programmers 42893 매칭 점수</a>

<br>

### 💡 조건

1. 검색어 `word`(길이 `1 <= len <= 12`, 영문자)와 HTML 문자열 배열 `pages`(`1 <= len <= 20`, 각 문자열 길이 `1,500` 이하)가 주어진다.
2. 각 웹페이지의 URL은 `<head>` 내 `<meta>` 태그로, 외부 링크는 `<a href="https://...">` 형태로 주어지며, 기본점수는 대소문자를 무시하고 알파벳 외 문자로 구분된 단어가 `word`와 완전히 일치하는 횟수이다.
3. 링크점수는 자신을 가리키는 외부 페이지들의 `(기본점수 / 외부 링크 수)` 총합이며, 매칭점수(`기본점수 + 링크점수`)가 가장 높은 웹페이지의 인덱스(동점 시 가장 작은 인덱스)를 반환한다.
4. **문자열 및 정규표현식 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```text
word = "blind"
pages = [
  <html lang="ko" xml:lang="ko" xmlns="http://www.w3.org/1999/xhtml">
  <head>
    <meta charset="utf-8">
    <meta property="og:url" content="https://a.com"/>
  </head>
  <body>
  Blind Lorem Blind ipsum dolor Blind test sit amet, consectetur adipiscing elit.
  <a href="https://b.com"> Link to b </a>
  </body>
  </html>,
  <html lang="ko" xml:lang="ko" xmlns="http://www.w3.org/1999/xhtml">
  <head>
    <meta charset="utf-8">
    <meta property="og:url" content="https://b.com"/>
  </head>
  <body>
  Suspendisse potenti. Vivamus venenatis tellus non turpis bibendum,
  <a href="https://a.com"> Link to a </a>
  blind sed congue urna varius. Suspendisse feugiat nisl ligula, quis malesuada felis hendrerit ut.
  <a href="https://c.com"> Link to c </a>
  </body>
  </html>,
  <html lang="ko" xml:lang="ko" xmlns="http://www.w3.org/1999/xhtml">
  <head>
    <meta charset="utf-8">
    <meta property="og:url" content="https://c.com"/>
  </head>
  <body>
  Ut condimentum urna at felis sodales rutrum. Sed dapibus cursus diam, non interdum nulla tempor nec. Phasellus rutrum enim at orci consectetu blind
  <a href="https://a.com"> Link to a </a>
  </body>
  </html>
]
```

#### 실행결과 1

```text
0
```

#### 예제 2

```text
word = "Muzi"
pages = [
  <html lang="ko" xml:lang="ko" xmlns="http://www.w3.org/1999/xhtml">
  <head>
    <meta charset="utf-8">
    <meta property="og:url" content="https://careers.kakao.com/interview/list"/>
  </head>
  <body>
  <a href="https://programmers.co.kr/learn/courses/4673"></a>#!MuziMuzi!)jayg07con&&
  </body>
  </html>,
  <html lang="ko" xml:lang="ko" xmlns="http://www.w3.org/1999/xhtml">
  <head>
    <meta charset="utf-8">
    <meta property="og:url" content="https://www.kakaocorp.com"/>
  </head>
  <body>
  con%	muzI92apeach&2<a href="https://hashcode.co.kr/tos"></a>
  	^
  </body>
  </html>
]
```

#### 실행결과 2

```text
1
```

<br>

### ⌨️ 문제 풀이

1. `word`와 각 페이지 문자열 `pages[i]`를 모두 소문자로 변환(`lower()`)한 뒤, `re.findall(r'[a-zA-Z]+', k)`로 알파벳 연속 토큰을 추출해 `word`와 일치하는 개수를 `base_score`에 누적한다.
2. `re.search(r'<meta[^>]*content="https://([\S]*)"/>', k).group(1)`으로 현재 페이지의 URL `page_name`을 추출하고, `re.findall(r'<a href="https://([\S]*)"', k)`로 외부 링크 목록 `other_link`와 개수 `other_link_score`를 구한다.
3. `score[page_name]`에 `[base_score, other_link_score]`를 저장하고, `link[page_name]`에 연결된 외부 URL들을 기록한다.
4. 모든 페이지를 파싱한 뒤 `link`를 순회하며 대상 페이지 `j`가 `score`에 존재하면 `score[l][0] / score[l][1]`을 `score[j]`에 추가한다. 마지막으로 `score`의 각 항목에 대해 `sum(score[case]) - score[case][1]`로 기본점수와 링크점수의 합을 `tmp`에 모아 `tmp.index(max(tmp))`를 반환한다.

```python
for l in link:
    for j in link[l]:
        if j in score:
            score[j].append(score[l][0] / score[l][1])

for case in score:
    tmp.append(sum(score[case]) - score[case][1])
```

<br>

### 🖥 소스 코드

```py
import re


def solution(word, pages):
    word = word.lower()
    score = {}
    link = {}

    tmp = []

    for i in range(len(pages)):
        k = pages[i].lower()

        base_score = 0
        for f in re.findall(r'[a-zA-Z]+'.format(word), k):
            if f == word:
                base_score += 1
        page_name = re.search(r'<meta[^>]*content="https://([\S]*)"/>', k).group(1)

        other_link = re.findall(r'<a href="https://([\S]*)"', k)
        other_link_score = len(other_link)

        score[page_name] = []
        score[page_name].append(base_score)
        score[page_name].append(other_link_score)

        if page_name not in link:
            link[page_name] = []

        for l in other_link:
            link[page_name].append(l)

    for l in link:
        for j in link[l]:
            if j in score:
                score[j].append(score[l][0] / score[l][1])

    for case in score:
        tmp.append(sum(score[case])-score[case][1])

    return tmp.index(max(tmp))
```

<br>

### 💾 느낀점

HTML에서 URL, 외부 링크, 영문 단어 단위를 뽑아내는 데 정규표현식이 큰 역할을 했다. `score[page_name]` 리스트에 기본점수, 외부 링크 수, 유입 링크점수를 함께 넣고 마지막에 `score[case][1]`을 빼는 방식으로 합산을 처리했다. 메타 태그 파싱 시 `property="og:url"` 속성까지 명시하고 본문 영역을 더 엄밀하게 분리하면 예외 케이스에도 더 견고할 것 같다.
