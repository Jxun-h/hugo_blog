---
author: ["Jxun-h"]
title: "[BOJ] 2750 수 정렬하기 with Python"
date: "2026-12-09 08:46:00+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "정렬", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/2750" target="_blank">BOJ 2750 수 정렬하기</a>

<br>

### 💡 조건

1.  N개의 수가 주어지면 **오름차순으로 정렬**해 한 줄에 하나씩 출력한다.

2.  N은 1,000 이하이고 각 수의 절댓값은 1,000 이하이며 **중복되지 않는다.**

3.  **정렬 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
5
5
2
3
4
1
```

#### 실행결과 1

```py
1
2
3
4
5
```

<br>

### ⌨️ 문제 풀이

1.  정렬 한 줄이면 끝난다. N이 1,000이라 어떤 정렬 방법을 쓰든 통과한다.

2.  코드는 `set` 으로 한 번 거른 뒤 정렬한다.
    문제에서 중복이 없다고 했으므로 결과는 같다.

    ```py
    arr = list(set(arr))

    arr.sort()
    ```

3.  입력도 `input()` 으로 받았다. 1,000줄이라 부담이 없다.
    같은 문제의 큰 버전인 2751번은 100만 줄이라 여기서부터 달라진다.

<br>

### 🖥 소스 코드

```py
count = int(input())
arr = []
for x in range(count):
    arr.append(int(input()))

arr = list(set(arr))

arr.sort()

for x in arr:
    print(x)
```

<br>

### 💾 느낀점

정렬 문제의 출발점이라 고민할 것이 없었다.
다만 입력 크기에 따라 받는 방법을 바꿔야 한다는 걸 다음 문제에서 바로 확인하게 된다.
