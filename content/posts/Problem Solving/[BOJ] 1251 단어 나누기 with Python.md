---
author: ["Jxun-h"]
title: "[BOJ] 1251 단어 나누기 with Python"
date: "2026-12-09 08:34:00+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "정렬", "문자열", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/1251" target="_blank">BOJ 1251 단어 나누기</a>

<br>

### 💡 조건

1.  단어를 **세 개의 작은 단어**로 나눈다. 각 조각의 길이는 1 이상이어야 한다.

2.  나눈 세 조각을 **각각 뒤집은 뒤** 원래 순서대로 다시 이어 붙인다.

3.  이렇게 만들 수 있는 단어 중 **사전 순으로 가장 앞서는 것**을 출력한다.

4.  단어는 영어 소문자로 이루어지고 길이는 3 이상 50 이하이다.

5.  **정렬, 문자열 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
mobitel
```

#### 실행결과 1

```py
bometil
```

<br>

### ⌨️ 문제 풀이

1.  자르는 위치는 **두 곳**뿐이다. 길이가 50이어도 경우의 수가 1,200가지 남짓이라
    전부 만들어 보고 가장 작은 것을 고르면 된다.

2.  코드는 재귀로 자른다. `solve` 가 앞의 두 조각을 정하고, 두 번 잘랐으면(`cnt == 2`)
    나머지를 세 번째 조각으로 붙여 결과를 만든다.

    ```py
    if cnt == 2:
        arr.append(string[last_idx - 1:])
        get_string(arr)
        arr.pop()
        return
    ```

3.  `get_string` 은 세 조각을 각각 뒤집어 이어 붙인다.
    `reverse()` 가 **제자리에서** 뒤집기 때문에 `deepcopy` 로 원본을 보존했다.

4.  만들어진 문자열을 전부 `ans` 에 모은 뒤 **정렬해서 첫 번째**를 출력한다.
    사전 순 비교는 문자열의 기본 비교라 따로 할 일이 없다.

<br>

### 🖥 소스 코드

```py
from sys import stdin
from copy import deepcopy

string = list(stdin.readline().rstrip())
length = len(string)
ans = []


# 세 단어 뒤집고 합치기
def get_string(array):
    temp = deepcopy(array)
    res = ''
    for i in temp:
        i.reverse()
        res += ''.join(i)

    ans.append(res)


def solve(cnt, arr, last_idx):
    global length

    if cnt == 2:
        arr.append(string[last_idx - 1:])
        get_string(arr)
        arr.pop()
        return

    for i in range(last_idx, length):
        arr.append(string[last_idx - 1:i])
        solve(cnt + 1, arr, i + 1)
        arr.pop()


solve(0, [], 1)
ans.sort()
print(ans[0])
```

<br>

### 💾 느낀점

경우의 수가 작을 때는 영리한 규칙을 찾기보다 **전부 만들어 보고 정렬**하는 쪽이 빠르고 안전했다.
`reverse()` 가 원본을 바꾼다는 점은 한 번 데어 봐야 기억에 남는 것 같다.
