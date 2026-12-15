---
author: ["Jxun-h"]
title: "[BOJ] 4589 Gnome Sequencing with Python"
date: "2026-12-15 18:22:00+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "구현", "정렬", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/4589" target="_blank">BOJ 4589 Gnome Sequencing</a>

<br>

### 💡 조건

1.  세 개의 수염 길이가 한 줄씩 N줄 주어진다.

2.  **오름차순이거나 내림차순**이면 `Ordered`, 아니면 `Unordered` 를 출력한다.

3.  맨 앞에 `Gnomes:` 한 줄을 먼저 출력한다.

4.  N은 30 미만이고, 세 수는 서로 다른 100 미만의 양의 정수다.

5.  **구현, 정렬 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
3
40 62 77
88 62 77
91 33 18
```

#### 실행결과 1

```py
Gnomes:
Ordered
Unordered
Ordered
```

<br>

### ⌨️ 문제 풀이

1.  정렬된 결과와 **원래 순서를 그대로 비교**하면 된다.

    ```py
    temp1, temp2 = sorted(data), sorted(data, reverse=True)
    if data == temp1 or data == temp2:
    ```

2.  오름차순 정렬 결과와 같으면 오름차순이고, 내림차순 정렬 결과와 같으면 내림차순이다.
    둘 중 하나라도 맞으면 `Ordered` 다.

3.  세 수를 직접 비교해도 되지만(`a < b < c` 또는 `a > b > c`),
    정렬 결과와 비교하면 개수가 늘어도 그대로 쓸 수 있다.

4.  제목 줄 `Gnomes:` 는 반복에 들어가기 전에 한 번만 출력한다.

<br>

### 🖥 소스 코드

```py
print('Gnomes:')
for _ in range(int(input())):
    data = list(map(int, input().split()))
    temp1, temp2 = sorted(data), sorted(data, reverse=True)
    if data == temp1 or data == temp2:
        print('Ordered')
    else:
        print('Unordered')
```

<br>

### 💾 느낀점

정렬한 리스트와 원본을 비교하는 방법은 개수에 상관없이 통하는 방식이라 자주 쓰게 된다.
출력에 제목 줄이 끼어 있는 형식이라, 반복 바깥에 두는 것만 챙기면 되는 문제였다.
