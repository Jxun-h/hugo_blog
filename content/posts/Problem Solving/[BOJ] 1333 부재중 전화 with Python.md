---
author: ["Jxun-h"]
title: "[BOJ] 1333 부재중 전화 with Python"
date: "2026-12-09 17:17:25+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "구현", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/1333" target="_blank">BOJ 1333 부재중 전화</a>

<br>

### 💡 조건

1.  앨범에 노래가 N곡 들어 있고 모든 노래의 길이는 L초다.

2.  노래와 노래 사이에는 **5초 동안 조용한 구간**이 있다.

3.  첫 곡이 시작되는 순간이 0초이고, 전화벨은 **D초에 한 번씩** 울린다.

4.  노래가 나오는 중에는 벨 소리를 듣지 못한다. 앨범이 끝난 뒤에는 들을 수 있다.

5.  전화벨을 **들을 수 있는 가장 빠른 시각**을 출력한다.

6.  **구현 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
2 5 7
```

#### 실행결과 1

```py
7
```

#### 예제 2

```py
4 5 20
```

#### 실행결과 2

```py
40
```

#### 예제 3

```py
6 9 20
```

#### 실행결과 3

```py
40
```

<br>

### ⌨️ 문제 풀이

1.  앨범 전체를 **1초 단위 배열**로 펼쳐 놓고, 그 자리가 노래인지 조용한 구간인지 표시했다.

2.  곡마다 `L` 개의 `False` 를 넣고, 마지막 곡이 아니면 뒤에 5개의 `True` 를 붙인다.
    `True` 가 조용한 구간이다.

    ```py
    for x in range(n):
        music += [False] * l
        if n-1 != x:
            music += [True] * 5
        else:
            break
    ```

3.  벨이 울리는 시각은 D, 2D, 3D, ... 이므로 `idx` 를 D씩 늘려 가며 그 자리를 확인한다.

4.  조용한 구간이면 그 시각을 출력하고 멈춘다.

5.  앨범 길이를 넘어가면 배열 범위를 벗어나 예외가 나는데, **그때의 `idx` 가 곧 답**이다.
    앨범이 끝난 뒤에는 언제든 들을 수 있기 때문이다.

    ```py
    except:
        print(idx)
    ```

6.  N과 L이 크지 않아 배열을 직접 만들어도 부담이 없다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

n, l, d = map(int, stdin.readline().split())

music = []
idx = d
for x in range(n):
    music += [False] * l
    if n-1 != x:
        music += [True] * 5
    else:
        break

try:
    while True:
        if music[idx] is not True:
            idx += d
        else:
            print(idx)
            break
except:
    print(idx)
```

<br>

### 💾 느낀점

시각마다 소리가 나는지 아닌지를 배열로 펼쳐 두니, 판정이 배열 조회 한 번으로 끝났다.
앨범이 끝난 경우를 예외로 받아 처리한 부분은, 길이를 미리 계산해 비교하는 쪽이 더 분명했을 것 같기도 하다.
