---
author: ["Jxun-h"]
title: "[BOJ] 2083 럭비 클럽 with Python"
date: "2026-12-10 10:10:30+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "구현", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/2083" target="_blank">BOJ 2083 럭비 클럽</a>

<br>

### 💡 조건

1.  각 줄에 **이름, 나이, 몸무게**가 주어진다.

2.  나이가 **17보다 많거나** 몸무게가 **80 이상**이면 `Senior`, 그 밖에는 `Junior` 다.

3.  입력의 마지막 줄은 `# 0 0` 이고 처리하지 않는다.

4.  이름과 분류를 함께 출력한다.

5.  **구현 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
Joe 16 34
Bill 18 65
Billy 17 65
Sam 17 85
# 0 0
```

#### 실행결과 1

```py
Joe Junior
Bill Senior
Billy Junior
Sam Senior
```

<br>

### ⌨️ 문제 풀이

1.  줄을 읽어 세 조각으로 나누고, **종료 줄인지 먼저** 확인한다.

    ```py
    if a == '#' and b == '0' and c == '0':
        break
    ```

2.  이름은 문자열 그대로 두고 나이와 몸무게만 정수로 바꿔 비교한다.

3.  조건은 **나이 초과**와 **몸무게 이상**으로 등호 위치가 다르므로 그대로 옮겨야 한다.

    ```py
    if int(b) > 17 or int(c) >= 80:
    ```

4.  둘 중 하나만 만족해도 성인부이므로 `or` 로 묶는다.

5.  출력은 이름과 분류를 공백으로 구분해 찍으면 된다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

while 1:
    a, b, c = stdin.readline().rstrip().split()
    if a == '#' and b == '0' and c == '0':
        break
    if int(b) > 17 or int(c) >= 80:
        print(a, 'Senior')
    else:
        print(a, 'Junior')
```

<br>

### 💾 느낀점

등호가 한쪽에만 붙어 있는 조건이라, 문제 문장을 한 번 더 확인하고 옮겼다.
종료 줄을 먼저 거르는 구조는 입력 끝이 정해진 문제에서 늘 같은 모양으로 쓰인다.
