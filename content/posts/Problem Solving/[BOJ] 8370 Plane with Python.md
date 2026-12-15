---
author: ["Jxun-h"]
title: "[BOJ] 8370 Plane with Python"
date: "2026-12-15 21:00:00+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "수학", "사칙연산", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/8370" target="_blank">BOJ 8370 Plane</a>

<br>

### 💡 조건

1.  비즈니스석은 **n1줄**이고 한 줄에 **k1개**, 이코노미석은 **n2줄**이고 한 줄에 **k2개**다.

2.  비행기의 **전체 좌석 수**를 출력한다.

3.  **수학, 사칙연산 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
2 5 3 20
```

#### 실행결과 1

```py
70
```

<br>

### ⌨️ 문제 풀이

1.  각 등급의 좌석 수는 **줄 수 × 한 줄의 좌석 수**다.

2.  둘을 더하면 전체가 된다.

    ```py
    print(arr[0]*arr[1] + arr[2]*arr[3])
    ```

3.  입력이 한 줄에 네 개이므로 리스트로 받아 인덱스로 썼다.

4.  곱셈 두 번과 덧셈 한 번이 전부다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

arr = list(map(int, stdin.readline().rstrip().split()))

print(arr[0]*arr[1] + arr[2]*arr[3])
```

<br>

### 💾 느낀점

문제 설명은 영어로 길지만 식은 곱셈 두 번이었다.
입력 순서만 헷갈리지 않으면 되는 문제라 변수 이름을 그대로 두고 인덱스로 처리했다.
