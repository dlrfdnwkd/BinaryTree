<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/images/banner-dark.svg">
  <img src="docs/images/banner-light.svg" alt="이진 탐색 트리. 작은 값은 왼쪽, 큰 값은 오른쪽. Java" width="100%">
</picture>

# 이진 탐색 트리

![Java](https://img.shields.io/badge/Java-ED8B00?style=flat-square&logo=openjdk&logoColor=white)

숫자를 넣고, 찾고, 순서대로 출력하는 이진 탐색 트리입니다. 2018년에 자료구조를 공부하며 직접 만들었습니다.

- **작은 값은 왼쪽, 큰 값은 오른쪽**에 넣습니다. 같은 값은 넣지 않습니다.
- 찾을 때는 한 번 비교할 때마다 한쪽만 따라 내려갑니다.
- 왼쪽 → 자신 → 오른쪽 순서로 방문해(중위 순회) 작은 값부터 출력합니다.

## 실행

```bash
javac -encoding MS949 *.java
java Main
```

메뉴에서 `1.삽입 2.찾기 3.보기 4.종료`를 고릅니다. 5, 2, 8을 넣고 보기를 누르면 이렇게 나옵니다.

```text
2 - 5 - 8 -
```

## 구조

| 파일 | 하는 일 |
|---|---|
| `Node.java` | 값 하나와 왼쪽, 오른쪽 자식 |
| `BinaryTree.java` | 삽입, 찾기, 중위 순회 |
| `Main.java` | 메뉴 |

## 알아 둘 점
- 삭제는 만들다 만 상태로 주석에 남아 있습니다.
- 스스로 균형을 맞추지 않아서, 정렬된 값을 차례로 넣으면 한 줄로 늘어집니다. 그 이유와 균형 트리는 [트리와 힙](https://github.com/dlrfdnwkd/computer-science/blob/main/Data-structure/%ED%8A%B8%EB%A6%AC%EC%99%80%20%ED%9E%99.md)에 정리했습니다.
