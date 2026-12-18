---
author: ["Jxun-h"]
title: "[Programmers] 베스트앨범 with Python"
date: "2026-12-18 15:40:10+09:00"
description: ""
summary: ""
tags: ["PS", "해시", "정렬", "프로그래머스"]
categories: ["Algorithm"]
series: ["Programmers"]
ShowToc: false
---

<br>

## 📌 <a href="https://school.programmers.co.kr/learn/courses/30/lessons/42579" target="_blank">Programmers 42579 베스트앨범</a>

<br>

### 💡 조건

1. 노래 장르 배열 `genres`와 재생 횟수 배열 `plays`(길이 `1` 이상 `10,000` 이하, 장르 `100`개 미만)가 주어지며 인덱스 `i`가 노래의 고유 번호이다.
2. 총 재생 횟수가 많은 장르 순으로, 장르 내에서는 재생 횟수가 많은 노래 순으로, 재생 횟수가 같으면 고유 번호가 낮은 순으로 장르별 최대 2곡을 수록한다.
3. 모든 장르의 총 재생 횟수는 서로 다르며, 속한 곡이 1곡뿐인 장르는 1곡만 수록한다.
4. **해시 및 정렬 유형의 문제**

<br>

### 🔖 예제 및 실행결과

| genres | plays | return |
| --- | --- | --- |
| ["classic", "pop", "classic", "classic", "pop"] | [500, 600, 150, 800, 2500] | [4, 1, 3, 0] |

<br>

### ⌨️ 문제 풀이

1. `collections.Counter`로 중복 없는 장르 목록 `gen_list`를 만든 뒤 딕셔너리 `dict_k`에 장르별 총 재생 횟수를 누적한다.
2. `dict_k.items()`를 총 재생 횟수 기준 내림차순으로 정렬해 `tmp_dict`를 만들고, 장르 이름만 순서대로 `dict_k` 리스트에 다시 담는다.
3. 정렬된 장르 순서대로 `genres`와 `plays`를 순회해 해당 장르에 속한 곡들의 재생 횟수 리스트를 `genre_music`에 모은다.
4. 각 장르별로 곡이 2곡 이상이면 `genre_music[x]`를 내림차순 정렬한 뒤 상위 2곡의 재생 횟수 `a[y]`에 해당하는 인덱스를 `plays`에서 찾아 `answer`에 추가한다. 같은 재생 횟수를 가진 곡이 여러 개(`len(list_val) >= 2`)이면 `answer`에 아직 없고 `genres[k] == dict_k[x]`인 가장 앞 인덱스를 선택한다.

```python
list_val = [i for i, value in enumerate(plays) if value == a[y]]
if len(list_val) >= 2:
    for k in list_val:
        if k in answer:
            continue
        if genres[k] == dict_k[x]:
            answer.append(k)
            break
```

<br>

### 🖥 소스 코드

```py
from collections import Counter as cc

def solution(genres, plays):
    answer = []

    gen_list = list(cc(genres))
    dict_k = {}

    for x in gen_list:
        dict_k[x] = 0

    for x, y in zip(genres, plays):
        dict_k[x] += y

    tmp_dict = sorted(dict_k.items(), reverse=True, key=lambda dict_k: dict_k[1])

    dict_k= []
    for step in range(len(tmp_dict)):
        dict_k.append(tmp_dict[step][0])

    genre_music = []

    for leng in range(len(dict_k)):
        tmp = []
        for x, y in zip(range(len(genres)), range(len(plays))):
            if genres[x] == dict_k[leng]:
                tmp.append(plays[y])

        genre_music.append(tmp)

    for x in range(len(dict_k)):
        if len(genre_music[x]) >= 2:
            a = sorted(genre_music[x], reverse=True)
            for y in range(2):
                list_val = [i for i, value in enumerate(plays) if value == a[y]]
                if len(list_val) >= 2:
                    for k in list_val:
                        if k in answer:
                            continue

                        if genres[k] == dict_k[x]:
                            answer.append(k)
                            break
                else:
                    answer.append(plays.index(a[y]))
        else:
            answer.append(plays.index(genre_music[x][0]))

    return answer
```

<br>

### 💾 느낀점

장르별 총 재생 횟수를 집계해 순서를 정하고, 장르별로 상위 2곡의 인덱스를 찾아 `answer`에 담는 방식으로 구현했다. 재생 횟수만 따로 모았다가 다시 `plays`에서 인덱스를 찾느라 코드가 다소 길어졌는데, 처음부터 `(재생 횟수, 고유 번호)` 쌍을 장르별 딕셔너리에 함께 저장해 정렬하면 단일 곡 장르에서의 중복 재생 횟수 처리까지 훨씬 간결해질 것 같다.
