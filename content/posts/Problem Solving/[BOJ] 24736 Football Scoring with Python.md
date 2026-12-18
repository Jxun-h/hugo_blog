---
author: ["Jxun-h"]
title: "[BOJ] 24736 Football Scoring with Python"
date: "2026-12-18 10:48:05+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "수학", "사칙연산", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/24736" target="_blank">BOJ 24736 Football Scoring</a>

<br>

### 💡 조건

1.  미식축구 두 팀(원정 팀, 홈 팀)의 득점 기록 **T, F, S, P, C**가 두 줄에 걸쳐 주어진다.

2.  각 득점의 배점은 **터치다운 6점, 필드골 3점, 세이프티 2점, 보너스 1점, 투포인트 컨버전 2점**이다.

3.  두 팀의 총점을 공백으로 구분해 한 줄에 출력한다.

4.  **수학, 사칙연산 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
1 3 0 0 1
3 1 1 1 1
```

#### 실행결과 1

```py
17 26
```

<br>

### ⌨️ 문제 풀이

1.  두 팀의 기록을 각각 정수 리스트 `a`, `b` 로 입력받는다.

2.  각 항목에 배점 `6, 3, 2, 1, 2` 를 곱해 더한 합계를 `ans` 리스트에 차례로 담는다.

    ```py
    ans.append(a[0] * 6 + a[1] * 3 + a[2] * 2 + a[3] * 1 + a[4] * 2)
    ans.append(b[0] * 6 + b[1] * 3 + b[2] * 2 + b[3] * 1 + b[4] * 2)
    print(*ans)
    ```

3.  언패킹 `print(*ans)` 로 두 팀의 점수를 공백으로 구분해 출력한다.

<br>

### 🖥 소스 코드

```py
ans = []
a, b = list(map(int, input().split())), list(map(int, input().split()))
ans.append(a[0] * 6 + a[1] * 3 + a[2] * 2 + a[3] * 1 + a[4] * 2)
ans.append(b[0] * 6 + b[1] * 3 + b[2] * 2 + b[3] * 1 + b[4] * 2)
print(*ans)
```

<br>

### 💾 느낀점

미식축구 득점별 배점을 그대로 가중합으로 계산하면 끝나는 문제였다.
항목 순서가 입력과 정확히 맞는지 확인하는 것 외에는 별다른 함정이 없었다.
