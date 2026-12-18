---
author: ["Jxun-h"]
title: "[Programmers] [3차] 자동완성 with Python"
date: "2026-12-18 15:40:55+09:00"
description: ""
summary: ""
tags: ["PS", "트라이", "문자열", "프로그래머스"]
categories: ["Algorithm"]
series: ["Programmers"]
ShowToc: false
---

<br>

## 📌 <a href="https://school.programmers.co.kr/learn/courses/30/lessons/17685" target="_blank">Programmers 17685 [3차] 자동완성</a>

<br>

### 💡 조건

1. 중복 없는 알파벳 소문자 단어 `N`개(`2 <= N <= 100,000`, 전체 길이 합 `2 <= L <= 1,000,000`)가 배열 `words`로 주어진다.
2. 각 단어를 검색할 때 학습된 다른 단어들과 구분되는 최소 접두사 길이만큼만 문자를 입력하면 자동완성된다.
3. 모든 단어를 찾기 위해 입력해야 하는 총 문자 수를 계산해 반환한다.
4. **트라이(Trie) 및 문자열 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 실행결과 예시

| words | result |
| --- | --- |
| ["go","gone","guild"] | 7 |
| ["abc","def","ghi","jklm"] | 4 |
| ["word","war","warrior","world"] | 15 |

<br>

### ⌨️ 문제 풀이

1. 중첩 딕셔너리 `trie`를 만들어 각 노드에 `[방문 횟수, 자식 딕셔너리]` 형태의 리스트 `[0, {}]`를 저장한다.
2. `words`의 각 `word`를 한 글자씩 따라 내려가며 `cur_trie.setdefault(w, [0, {}])`로 노드를 생성하고 해당 문자를 거친 단어 수 `cur_trie[w][0]`을 `1`씩 증가시킨다.
3. 다시 `words`의 각 `word`에 대해 루트부터 인덱스 `i`로 내려가며 `cur_trie[word[i]][0] == 1`이 되는 순간(해당 접두사를 가진 단어가 유일해지는 지점) 반복을 멈춘다.
4. 중간에 멈췄든 단어 끝까지 내려갔든 입력한 문자 수는 `1 + i`이므로 이를 `result`에 누적해 반환한다.

```python
for i in range(len(word)):
    if cur_trie[word[i]][0] == 1:
        break
    cur_trie = cur_trie[word[i]][1]
result += 1 + i
```

<br>

### 🖥 소스 코드

```py
def solution(words):
    words.sort()
    trie = {}

    for word in words:
        cur_trie = trie
        for w in word:
            cur_trie.setdefault(w, [0, {}])
            cur_trie[w][0] += 1
            cur_trie = cur_trie[w][1]

    result = 0
    for word in words:
        cur_trie = trie
        for i in range(len(word)):
            if cur_trie[word[i]][0] == 1:
                break
            cur_trie = cur_trie[word[i]][1]
        result += 1 + i

    return result
```

<br>

### 💾 느낀점

단어 수와 총 길이 합이 크기 때문에 접두사 공유 횟수를 트라이 노드에 기록하는 방식으로 $O(L)$에 풀었다. 별도 노드 클래스를 만들지 않고 `[count, children_dict]` 구조와 `setdefault`를 활용하니 트라이 구현이 훨씬 간결하게 정리되었다.
