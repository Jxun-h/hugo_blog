---
author: ["Jxun-h"]
title: "[BOJ] 25183 인생은 한 방 with Python"
date: "2026-12-09 10:47:05+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "문자열", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/25183" target="_blank">BOJ 25183 인생은 한 방</a>

<br>

### 💡 조건

1.  대문자 N개로 이루어진 로또 문자열이 주어진다.

2.  **인접한 문자가 모두 사전상에서 이웃한, 길이 5 이상의 부분 문자열**이 있으면 당첨이다.

3.  `C` 의 이웃은 `B` 와 `D` 이고, `Z` 의 이웃은 `Y` 하나이며 **자기 자신과는 이웃하지 않는다.**

4.  당첨이면 `YES`, 아니면 `NO` 를 출력한다.

5.  N은 5 이상 100,000 이하다.

6.  **문자열 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
10
ABABAWILSF
```

#### 실행결과 1

```py
YES
```

#### 예제 2

```py
10
SOGAAAAANG
```

#### 실행결과 2

```py
NO
```

#### 예제 3

```py
10
WEABCBCDEP
```

#### 실행결과 3

```py
YES
```

<br>

### ⌨️ 문제 풀이

1.  길이 5 이상이면 되므로 **길이가 정확히 5인 구간**만 확인하면 충분하다.
    더 긴 구간은 그 안에 길이 5짜리를 포함하기 때문이다.

2.  시작 위치 `i` 를 옮겨 가며 다섯 글자짜리 창을 본다.

    ```py
    for i in range(n - 4):
    ```

3.  창 안에서 **이웃한 두 글자의 코드 값 차이가 1인지** 확인한다.
    앞뒤 어느 쪽으로 1 차이가 나든 이웃이다.

    ```py
    if ord(arr[j - 1]) + 1 == ord(arr[j]) or ord(arr[j - 1]) - 1 == ord(arr[j]):
        continue
    ```

4.  `A` 와 `Z` 는 한쪽에만 이웃이 있어 따로 적어 두었지만,
    알파벳 바깥 글자가 들어오지 않으므로 결국 위의 일반 조건에 포함된다.

5.  한 쌍이라도 어긋나면 그 창은 실패이므로 `tf` 를 내린다.
    창 하나라도 성공하면 더 볼 필요가 없어 바로 멈춘다.

6.  자기 자신과는 이웃하지 않으므로 `AAAAA` 같은 경우는 차이가 0이라 자연히 걸러진다.

<br>

### 🖥 소스 코드

```py
from sys import stdin


n = int(stdin.readline())
arr = stdin.readline().rstrip()
tf = True

for i in range(n - 4):
    tf = True
    for j in range(i + 1, i + 5):
        if arr[j - 1] == 'A' and ord(arr[j - 1]) + 1 == ord(arr[j]):
            continue

        if arr[j - 1] == 'Z' and ord(arr[j - 1]) - 1 == ord(arr[j]):
            continue

        if ord(arr[j - 1]) + 1 == ord(arr[j]) or ord(arr[j - 1]) - 1 == ord(arr[j]):
            continue
        else:
            tf = False

    if tf:
        break

print('YES' if tf else 'NO')
```

<br>

### 💾 느낀점

"길이 5 이상"이라는 조건을 "길이 정확히 5"로 바꿔 읽는 순간 확인할 범위가 확 줄어들었다.
이웃 여부를 코드 값의 차이로 바꾸면 알파벳 양 끝을 특별히 다루지 않아도 된다는 것도 같이 확인했다.
