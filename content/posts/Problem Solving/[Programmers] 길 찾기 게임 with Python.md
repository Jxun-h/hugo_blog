---
author: ["Jxun-h"]
title: "[Programmers] 길 찾기 게임 with Python"
date: "2026-12-18 15:40:15+09:00"
description: ""
summary: ""
tags: ["PS", "트리", "정렬", "프로그래머스"]
categories: ["Algorithm"]
series: ["Programmers"]
ShowToc: false
---

<br>

## 📌 <a href="https://school.programmers.co.kr/learn/courses/30/lessons/42892" target="_blank">Programmers 42892 길 찾기 게임</a>

<br>

### 💡 조건

1. `nodeinfo`에는 `1`번부터 `N`번(`1 <= N <= 10,000`) 노드의 `[x, y]` 정수 좌표(`0 <= x, y <= 100,000`)가 순서대로 주어진다.
2. 모든 노드의 `x` 좌표는 서로 다르며, 부모 노드의 `y` 값은 자식보다 크고 왼쪽 서브트리는 `x`가 작고 오른쪽 서브트리는 `x`가 큰 이진트리를 이룬다(트리 깊이 `1,000` 이하).
3. 구성된 이진트리의 전위 순회(preorder)와 후위 순회(postorder) 결과를 `[전위 순회, 후위 순회]` 2차원 배열로 반환한다.
4. **트리 및 정렬 유형의 문제**

<br>

### 🔖 예제 및 실행결과

| nodeinfo | result |
| --- | --- |
| [[5,3],[11,5],[13,3],[3,5],[6,1],[1,3],[8,6],[7,2],[2,2]] | [[7,4,6,9,1,8,5,2,3],[9,6,5,8,1,4,3,2,7]] |

<br>

### ⌨️ 문제 풀이

1. 트리 깊이가 최대 `1,000`까지 커질 수 있으므로 `sys.setrecursionlimit(int(1e6))`으로 재귀 한도를 늘리고, `data`, `left`, `right` 속성을 갖는 `Tree` 클래스를 정의한다.
2. `nodeinfo`를 `y` 좌표 내림차순(`key=lambda k: -k[1]`)으로 정렬해 `new_node`를 만들면 루트부터 위쪽 레벨 순서대로 노드를 삽입할 수 있다.
3. 첫 노드를 `root`로 두고 나머지 노드는 `root`에서 시작해 `node[0] < current.data[0]`이면 왼쪽, `node[0] > current.data[0]`이면 오른쪽으로 내려가 빈 자리에 `Tree(node)`를 연결한다.
4. `preorder(root, nodeinfo)`와 `postorder(root, nodeinfo)`를 재귀 호출해 `nodeinfo.index(node.data) + 1`로 원래 노드 번호를 전역 리스트 `pre`, `post`에 기록한 뒤 `[pre, post]`를 반환한다.

```python
if node[0] < current.data[0]:
    if current.left:
        current = current.left
        continue
    else:
        current.left = Tree(node)
        break
```

<br>

### 🖥 소스 코드

```py
import sys
sys.setrecursionlimit(int(1e6))


class Tree:
    def __init__(self, data, left=None, right=None):
        self.data = data
        self.left = left
        self.right = right


pre = []
post = []


def preorder(node, nodeinfo):
    pre.append(nodeinfo.index(node.data) + 1)
    if node.left:
        preorder(node.left, nodeinfo)
    if node.right:
        preorder(node.right, nodeinfo)


def postorder(node, nodeinfo):
    if node.left:
        postorder(node.left, nodeinfo)

    if node.right:
        postorder(node.right, nodeinfo)

    post.append(nodeinfo.index(node.data) + 1)


def solution(nodeinfo):
    new_node = sorted(nodeinfo, key=lambda k: -k[1])

    root = None
    for node in new_node:
        if not root:
            root = Tree(node)
        else:
            current = root
            while 1:
                if node[0] < current.data[0]:
                    if current.left:
                        current = current.left
                        continue
                    else:
                        current.left = Tree(node)
                        break

                if node[0] > current.data[0]:
                    if current.right:
                        current = current.right
                        continue
                    else:
                        current.right = Tree(node)
                        break

                break

    preorder(root, nodeinfo)
    postorder(root, nodeinfo)

    return [pre, post]
```

<br>

### 💾 느낀점

`y` 좌표 기준으로 내림차순 정렬하면 이진 탐색 트리 삽입 규칙만으로 트리를 그대로 복원할 수 있다는 점이 핵심이었다. `Tree` 노드에 좌표와 함께 노드 번호를 미리 담아두고 `pre`, `post`를 `solution` 내부 지역 변수로 관리하면 `index()` 탐색 비용과 전역 상태 의존을 함께 없앨 수 있을 것 같다.
