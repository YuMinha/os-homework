<h1 align="center">🧵 OS Homework</h1>
<p align="center">
  운영체제 과제 아카이브 · C / POSIX<br>
  <sub>같은 연립방정식 문제를 <b>단일 스레드 → 멀티 프로세스 → 멀티 스레드 → 스레드 풀</b> 로 확장해 나간 시리즈</sub>
</p>

---

### 📂 과제

| | 폴더 | 주제 |
|:--:|---|---|
| **0** | [`homework-0`](homework-0) | 2×2 연립방정식 · 이진 파일 I/O 입문 |
| **1** | [`homework-1`](homework-1) | Gaussian Elimination · 단일 프로세스 / 단일 스레드 |
| **2** | [`homework-2`](homework-2) | 멀티 프로세스 + 공유 메모리로 작업 분할 |
| **3** | [`homework-3`](homework-3) | Pthread 멀티 스레드로 작업 분할 |
| **4** | [`homework-4`](homework-4) | Thread pool + 시간·병렬성 측정 |

> $n \times n$ 행렬 `A` 와 $n$ 벡터 `B` 를 이진 파일에서 읽어 $AX = B$ 의 해 $X$ 를 구해 저장합니다.

### 🗂 공통 구성

```
hwN.c          과제 본체
wrapper.c/h    POSIX API 래퍼
showdata.c     이진 파일 덤프
hwdiff.c       정답 비교
test.sh        전체 테스트
```

### ▶️ 실행

```bash
git clone --recurse-submodules https://github.com/YuMinha/os-homework.git
cd os-homework/homework-3 && make && ./test.sh
```

<details>
<summary>⚠️ Windows에서 <code>homework-2</code>, <code>homework-4</code> 체크아웃이 실패한다면</summary>

원본 레포에 `*:Zone.Identifier` 파일이 커밋되어 있습니다. 파일명의 `:` 는 Windows에서 사용할 수 없어 체크아웃 단계에서 막힙니다.
원본 레포에서 해당 파일을 삭제하면 해결됩니다. (Linux · macOS · GitHub 웹에서는 정상)
</details>

<p align="center"><sub>각 폴더는 원본 레포를 참조하는 git submodule 입니다 · 안드로이드 실습은 <a href="https://github.com/YuMinha/android-study">android-study</a></sub></p>
