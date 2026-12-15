---
author: ["Jxun-h"]
title: "[BOJ] 5565 영수증 with Python"
date: "2026-12-15 18:33:10+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "구현", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/5565" target="_blank">BOJ 5565 영수증</a>

<br>

### 💡 조건

1.  책 10권의 **총 가격**이 주어진다.

2.  이어서 가격을 읽을 수 있는 **9권의 가격**이 한 줄에 하나씩 주어진다.

3.  읽을 수 없는 한 권의 가격을 출력한다.

4.  **구현 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
9850
1050
800
420
380
600
820
2400
1800
980
```

#### 실행결과 1

```py
600
```

<br>

### ⌨️ 문제 풀이

1.  총합에서 아는 9권의 합을 빼면 남은 한 권의 가격이다.

2.  9줄을 읽어 더하는 부분을 리스트 컴프리헨션 안에 넣어 **한 줄로** 적었다.

    ```py
    print(int(stdin.readline().rstrip()) - sum([int(stdin.readline().rstrip()) for x in range(9)]))
    ```

3.  총 가격을 먼저 읽고 그다음 9줄을 읽어야 하므로, **읽는 순서**가 중요하다.
    파이썬은 식의 왼쪽부터 평가하므로 이 순서가 유지된다.

4.  한 줄로 줄이면 짧지만, 읽는 순서에 의존하게 되어 두 줄로 나누는 쪽이 안전하다.

<br>

### 🖥 소스 코드

```py
from sys import stdin
print(int(stdin.readline().rstrip()) - sum([int(stdin.readline().rstrip()) for x in range(9)]))
```

<br>

### 💾 느낀점

뺄셈 한 번이면 끝나는 문제라 코드를 얼마나 줄일 수 있는지에 눈이 갔다.
다만 한 줄에 몰아넣으면 입력을 읽는 순서가 식의 평가 순서에 달리게 돼서, 지금이라면 나눠 썼을 것 같다.
