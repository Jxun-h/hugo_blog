---
author: ["Jxun-h"]
title: "[BOJ] 1991 트리 순회 with Python"
date: "2026-12-15 21:45:05+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "트리", "재귀", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/1991" target="_blank">BOJ 1991 트리 순회</a>

<br>

### 💡 조건

1.  이진 트리가 **노드와 두 자식**의 형태로 주어진다. 자식이 없으면 `.` 이다.

2.  **전위·중위·후위 순회** 결과를 각각 한 줄씩 출력한다.

3.  **트리, 재귀 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
7
A B C
B D .
C E F
E . .
F . G
D . .
G . .
```

#### 실행결과 1

```py
ABDCEFG
DBAECFG
DBEGFCA
```

<br>

### ⌨️ 문제 풀이

1.  노드 정보를 담을 클래스를 만들고, 입력 순서대로 리스트에 담았다.

2.  순회는 모두 **재귀**로 쓴다. 세 가지는 **방문 순서만** 다르다.

    - 전위: 루트 → 왼쪽 → 오른쪽
    - 중위: 왼쪽 → 루트 → 오른쪽
    - 후위: 왼쪽 → 오른쪽 → 루트

    ```py
    def preorder(node):
        print(node.data, end='')
        ...
    ```

3.  자식이 `.` 이면 빈 문자열로 바꿔 두고, 비어 있지 않을 때만 들어간다.

4.  노드를 이름으로 찾아야 해서 리스트를 훑는데, **딕셔너리**에 담으면 바로 찾을 수 있다.

5.  루트는 항상 A다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

n = int(stdin.readline())
treelist = []


class Node:
    def __init__(self, data):
        self.data = data
        self.left = None
        self.right = None


for i in range(n):
    a, b, c = list(stdin.readline().rstrip().split())
    node = Node(a)
    if b == '.':
        b = ''

    if c == '.':
        c = ''

    node.left = b
    node.right = c
    treelist.append(node)


def preorder(node):
    print(node.data, end='')
    if node.left != '':
        preorder(node.left)
    if node.right != '':
        preorder(node.right)


def inorder(node):
    if node.left != '':
        inorder(node.left)

    print(node.data, end='')
    if node.right != '':
        inorder(node.right)


def postorder(node):
    if node.left != '':
        postorder(node.left)

    if node.right != '':
        postorder(node.right)
    print(node.data, end='')


for i in range(n):
    for j in range(n):
        if treelist[i].data == treelist[j].left:
            treelist[j].left = treelist[i]

        elif treelist[i].data == treelist[j].right:
            treelist[j].right = treelist[i]

preorder(treelist[0])
print()
inorder(treelist[0])
print()
postorder(treelist[0])
print()
```

<br>

### 💾 느낀점

세 가지 순회가 재귀 호출의 순서만 다르다는 점을 코드로 나란히 보면 차이가 분명해진다.
노드를 이름으로 찾는 부분만 자료구조를 바꾸면 더 깔끔해질 자리였다.
