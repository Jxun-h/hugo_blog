---
author: ["Jxun-h"]
title: "[BOJ] 4470 줄번호 with Python"
date: "2026-12-09 10:17:00+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "문자열", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/4470" target="_blank">BOJ 4470 줄번호</a>

<br>

### 💡 조건

1.  첫째 줄에 줄의 수 N이 주어지고, 다음 N개의 줄에 각 줄의 내용이 주어진다.

2.  각 문장 앞에 **줄 번호**를 붙여 출력한다. 번호는 1번부터 시작한다.

3.  형식은 `번호. 내용` 이다.

4.  각 줄의 글자 수는 50을 넘지 않는다.

5.  **문자열 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
5
Lionel Cosgrove
Alice
Columbus and Tallahassee
Shaun and Ed
Fido
```

#### 실행결과 1

```py
1. Lionel Cosgrove
2. Alice
3. Columbus and Tallahassee
4. Shaun and Ed
5. Fido
```

<br>

### ⌨️ 문제 풀이

1.  줄 번호가 1부터 시작하므로 반복문의 범위를 **1부터 N까지**로 잡는다.
    그러면 인덱스에 1을 더할 일도 없다.

    ```py
    for i in range(1, int(input()) + 1):
    ```

2.  `range` 의 끝 값을 읽을 때 첫 줄을 함께 읽는다.
    이 식은 반복이 시작될 때 한 번만 평가되므로 입력이 꼬이지 않는다.

3.  출력은 `format` 으로 번호와 내용을 끼워 넣는다.
    점과 공백은 형식 문자열에 그대로 적는다.

    ```py
    print("{}. {}".format(i, input().rstrip()))
    ```

4.  반복문 안에서 입력을 받으므로 줄을 따로 모아 둘 필요가 없다.

<br>

### 🖥 소스 코드

```py
for i in range(1, int(input()) + 1):
    print("{}. {}".format(i, input().rstrip()))
```

<br>

### 💾 느낀점

출력 형식만 맞추면 되는 문제라 `format` 안에 점까지 같이 넣어 한 줄로 끝냈다.
반복 범위를 1부터 잡는 작은 선택이 인덱스 보정을 아예 없애 준다는 걸 다시 확인했다.
