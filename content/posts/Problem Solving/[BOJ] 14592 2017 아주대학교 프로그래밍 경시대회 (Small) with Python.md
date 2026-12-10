---
author: ["Jxun-h"]
title: "[BOJ] 14592 2017 아주대학교 프로그래밍 경시대회 (Small) with Python"
date: "2026-12-10 09:10:25+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "구현", "정렬", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/14592" target="_blank">BOJ 14592 2017 아주대학교 프로그래밍 경시대회 (Small)</a>

<br>

### 💡 조건

1.  참가자의 수 N이 주어진다. (1 ≤ N ≤ 3)

2.  참가자마다 **점수 S<sub>i</sub>**, **제출 횟수 C<sub>i</sub>**, **마지막으로 점수를 획득한 시간 L<sub>i</sub>** 가 주어진다.

3.  **점수가 높을수록** 상위이고, 같으면 **제출 횟수가 적을수록**, 그것도 같으면 **마지막 업로드 시간이 빠를수록** 상위다.

4.  1등을 하는 참가자의 **번호**를 출력한다.

5.  **구현, 정렬 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
2
620 7 179
300 5 100
```

#### 실행결과 1

```py
1
```

#### 예제 2

```py
3
300 5 100
620 7 179
600 9 150
```

#### 실행결과 2

```py
2
```

<br>

### ⌨️ 문제 풀이

1.  참가자가 최대 세 명이라 **앞에서부터 한 명씩 비교**하며 1등을 갱신하는 방식으로 풀었다.

2.  첫 참가자를 일단 1등으로 두고 시작한다.

3.  그다음부터는 세 가지 기준을 순서대로 확인한다.
    점수가 더 높으면 바로 교체하고, 점수가 같으면 제출 횟수를, 그것도 같으면 업로드 시간을 본다.

    ```py
    elif c > arr[step][1] and s == arr[step][0]:
        s, c, l = arr[step][0], arr[step][1], arr[step][2]
        rank = step + 1
    ```

4.  기준이 세 개라 조건도 세 갈래로 늘어나는데, **앞 기준이 같다는 조건을 함께 적어야** 순서가 뒤집히지 않는다.

5.  번호는 1부터 세므로 인덱스에 1을 더해 보관한다.

6.  세 값이 모두 같은 참가자는 없다고 했으므로 동점 처리를 따로 할 필요가 없다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

arr = []
n = int(stdin.readline().rstrip())

for step in range(n):
    arr.append(list(map(int, stdin.readline().rstrip().split())))

for step in range(n):
    if step == 0:
        s, c, l = arr[step][0], arr[step][1], arr[step][2]
        rank = 1

    elif s < arr[step][0]:
        s, c, l = arr[step][0], arr[step][1], arr[step][2]
        rank = step + 1

    elif c > arr[step][1] and s == arr[step][0]:
        s, c, l = arr[step][0], arr[step][1], arr[step][2]
        rank = step + 1

    elif l > arr[step][2] and s == arr[step][0] and c == arr[step][1]:
        s, c, l = arr[step][0], arr[step][1], arr[step][2]
        rank = step + 1

print(rank)
```

<br>

### 💾 느낀점

정렬 함수에 키를 넘기면 한 줄로 끝날 일을 조건문으로 풀었는데, 참가자가 셋뿐이라 그대로 두었다.
기준이 여러 개일 때 앞 기준이 같다는 조건을 빠뜨리면 조용히 틀리는 유형이라 그 부분만 확인했다.
