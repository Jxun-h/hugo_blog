---
author: ["Jxun-h"]
title: "[BOJ] 5928 Contest Timing with Python"
date: "2026-12-15 18:40:10+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "구현", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/5928" target="_blank">BOJ 5928 Contest Timing</a>

<br>

### 💡 조건

1.  시작 시각은 **11일 11시 11분**으로 고정이다.

2.  끝낸 시각(일·시·분)이 주어질 때 **걸린 시간을 분 단위**로 출력한다.

3.  끝낸 시각이 시작보다 이르면 **-1** 을 출력한다.

4.  일(D)은 11에서 14 사이다.

5.  **구현 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
12 13 14
```

#### 실행결과 1

```py
1563
```

<br>

### ⌨️ 문제 풀이

1.  날짜와 시각을 직접 빼면 자리 빌림을 신경 써야 해서 `datetime` 에 맡겼다.

2.  시작 시각과 끝낸 시각을 모두 `datetime` 으로 만들어 **먼저 크기를 비교**한다.
    끝이 더 이르면 -1을 출력하고 끝낸다.

    ```py
    if end < start:
        print(-1)
    ```

3.  끝낸 시각에서 **11일 11시간 11분을 빼면** 시작 시각으로부터 지난 시간이 남는다.

    ```py
    t = end - datetime.timedelta(days=11, hours=11, minutes=11)
    ```

4.  남은 값을 분으로 바꿔 출력한다. 하루는 1,440분이다.

5.  전부 분으로 환산해 빼는 방법(`D*1440 + H*60 + M` 끼리 빼기)이 더 짧다.
    모듈을 쓴 것은 자리 빌림을 직접 적지 않으려는 선택이었다.

<br>

### 🖥 소스 코드

```py
from sys import stdin
import datetime
start = datetime.datetime.strptime('11 11 11', '%d %H %M')
end = datetime.datetime.strptime(stdin.readline().rstrip(), '%d %H %M')

if end < start:
    print(-1)
else:
    t = end - datetime.timedelta(days=11, hours=11, minutes=11)
    if end.day == 11:
        print(t.hour * 60 + t.minute)
    else:
        print(t.day * 1440 + t.hour * 60 + t.minute)
```

<br>

### 💾 느낀점

날짜가 걸린 시간 계산이라 모듈을 썼는데, 시작 시각이 고정이라 분으로 환산하는 쪽이 훨씬 간단했을 것 같다.
그래도 "먼저 비교하고 빼기"라는 순서를 지킨 덕분에 음수 처리에서 헤매지는 않았다.
