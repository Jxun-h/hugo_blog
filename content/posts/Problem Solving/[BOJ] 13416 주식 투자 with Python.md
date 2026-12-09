---
author: ["Jxun-h"]
title: "[BOJ] 13416 주식 투자 with Python"
date: "2026-12-09 17:17:30+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "구현", "그리디", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/13416" target="_blank">BOJ 13416 주식 투자</a>

<br>

### 💡 조건

1.  테스트 케이스마다 N일 동안의 **세 회사 주식 수익 데이터**가 주어진다.

2.  하루에 **최대 한 회사**의 주식만 살 수 있고, 산 주식은 그날 장이 닫힐 때 모두 판다.

3.  수익이 날 것 같지 않으면 그날은 **사지 않아도 된다.**

4.  N일 동안 얻을 수 있는 **최대 수익**을 출력한다.

5.  **구현, 그리디 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
2
4
500 800 200
300 0 300
-100 -200 -400
600 200 300
3
451 234 309
224 334 467
143 246 245
```

#### 실행결과 1

```py
1700
1164
```

<br>

### ⌨️ 문제 풀이

1.  하루의 선택이 다음 날에 영향을 주지 않으므로, **매일 가장 수익이 큰 회사**를 고르면 그대로 최댓값이 된다.

2.  하루치 세 값 중 최댓값을 구한다.

    ```py
    cost = max(list(map(int, stdin.readline().rstrip().split())))
    ```

3.  그 최댓값이 **0보다 클 때만** 더한다. 손해만 나는 날은 사지 않는 것이 이득이기 때문이다.

4.  테스트 케이스마다 누적값을 0으로 되돌리고 시작한다.

5.  하루씩 독립적으로 판단하면 되는 구조라 추가로 들고 다닐 상태가 없다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

for step in range(int(stdin.readline().rstrip())):
    result = 0
    for days in range(int(stdin.readline().rstrip())):
        cost = max(list(map(int, stdin.readline().rstrip().split())))
        if cost > 0:
            result += cost
    print(result)
```

<br>

### 💾 느낀점

문제 설명은 길지만 하루하루가 독립이라 매일 최선을 고르면 끝나는 문제였다.
손해인 날을 건너뛸 수 있다는 조건이 없었다면 답이 달라졌을 텐데, 그 한 줄이 이 문제의 전부였다고 생각한다.
