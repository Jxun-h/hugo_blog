---
author: ["Jxun-h"]
title: "[BOJ] 11586 지영 공주님의 마법 거울 with Python"
date: "2026-12-09 10:30:35+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "문자열", "구현", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/11586" target="_blank">BOJ 11586 지영 공주님의 마법 거울</a>

<br>

### 💡 조건

1.  N×N 크기의 거울에 비친 모습이 주어진다.

2.  거울의 심리상태 K가 **1이면 그대로**, **2면 좌우 반전**, **3이면 상하 반전**해 출력한다.

3.  N은 2 이상 100 이하이고, 거울의 상은 알파벳 대소문자로 표현된다.

4.  **문자열, 구현 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
8
OOOOOOOO
OKKOOEEO
OKKOOEEO
OOOSSOOO
OOOSSOOO
OAOOOOAO
OOAAAAOO
OOOOOOOO
3
```

#### 실행결과 1

```py
OOOOOOOO
OOAAAAOO
OAOOOOAO
OOOSSOOO
OOOSSOOO
OKKOOEEO
OKKOOEEO
OOOOOOOO
```

<br>

### ⌨️ 문제 풀이

1.  좌우 반전은 **각 줄의 글자 순서**를, 상하 반전은 **줄의 순서**를 뒤집는 것이다.
    둘 다 슬라이싱 `[::-1]` 로 끝난다.

2.  입력은 줄 단위로 리스트에 담아 둔다.

    ```py
    mirror = [input() for _ in range(n)]
    ```

3.  K가 1이면 받은 그대로 출력한다.

4.  K가 2면 **줄마다** 글자를 뒤집는다.
    줄의 순서는 그대로 둬야 한다.

    ```py
    print(*[i[::-1] for i in mirror], sep='\n')
    ```

5.  K가 3이면 **리스트 자체**를 뒤집는다. 줄 안의 글자는 건드리지 않는다.

    ```py
    print(*mirror[::-1], sep='\n')
    ```

6.  세 경우 모두 `sep='\n'` 으로 한 번에 출력하므로 반복문이 필요 없다.

<br>

### 🖥 소스 코드

```py
n = int(input())
mirror = [input() for _ in range(n)]
k = int(input())
 
if k == 1:
    print(*mirror, sep='\n')
elif k == 2:
    print(*[i[::-1] for i in mirror], sep='\n')
else:
    print(*mirror[::-1], sep='\n')
```

<br>

### 💾 느낀점

좌우와 상하의 차이가 "무엇을 뒤집느냐"의 차이로 그대로 드러나서, 세 경우가 전부 한 줄씩이 됐다.
같은 슬라이싱이 적용 대상에 따라 다른 변환이 된다는 점이 보기 좋았다.
