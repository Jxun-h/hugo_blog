---
author: ["Jxun-h"]
title: "[BOJ] 24082 立方体 (Cube) with Python"
date: "2026-12-18 10:28:20+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "수학", "사칙연산", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/24082" target="_blank">BOJ 24082 立方体 (Cube)</a>

<br>

### 💡 조건

1.  정육면체 한 변의 길이 **X** (1 ≤ X ≤ 1,000)가 주어진다.

2.  정육면체의 부피(**X³**)를 단위 없이 출력한다.

3.  **수학, 사칙연산 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
4
```

#### 실행결과 1

```py
64
```

#### 예제 2

```py
1
```

#### 실행결과 2

```py
1
```

#### 예제 3

```py
999
```

#### 실행결과 3

```py
997002999
```

<br>

### ⌨️ 문제 풀이

1.  정수를 입력받아 거듭제곱 연산자 `** 3` 으로 세제곱을 구해 출력한다.

    ```py
    print(int(input()) ** 3)
    ```

<br>

### 🖥 소스 코드

```py
print(int(input()) ** 3)
```

<br>

### 💾 느낀점

정육면체 부피 공식인 세제곱을 그대로 옮기면 끝나는 문제였다.
