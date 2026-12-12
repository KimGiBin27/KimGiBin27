# 반도체 설계 자동화 실습 노트

**Digital IC Design · Linux · RTL 디버깅**

RTL을 작성하고, 시뮬레이션과 합성을 실행한 다음, 로그에서 실패 원인을 찾아 수정하는 과정을 정리합니다.

[합성 로그 실습](#합성-로그-실습) · [설계 흐름](#설계-흐름) · [Linux 명령 모음](#linux-명령-모음)

---

## 합성 로그 실습

> [!NOTE]
> 합성 도구가 Counter.sv를 찾지 못한다면, 먼저 실행 위치와 실제 파일명을 확인합니다. 일반적인 Linux 파일시스템에서는 Counter.sv와 counter.sv가 서로 다른 이름입니다.

아래 코드는 임시 폴더에 **실습용 로그**를 만들고, 오류 메시지와 실제 파일명을 비교합니다. 전체 블록을 Bash에 복사해 실행할 수 있습니다.

```bash
(
  set -eu
  workdir="$(mktemp -d)"
  cd "$workdir"
  mkdir -p rtl logs archive
  touch rtl/counter.sv
  printf '%s\n' '[START] synthesis' '[ERROR] Cannot open rtl/Counter.sv' > logs/synth.log

  pwd
  tail -n 10 logs/synth.log
  ls -al rtl
  cp logs/synth.log archive/synth-failed.log
)
```

**확인할 것** · 로그의 파일명은 `rtl/Counter.sv`, 목록에 표시되는 이름은 `rtl/counter.sv`입니다. 실제 프로젝트에서는 합성 스크립트의 입력 경로를 실제 파일명에 맞춘 뒤 다시 실행하고, 이전 로그와 새 로그를 비교합니다.

## 설계 흐름

```mermaid
flowchart TD
    rtl["RTL 작성 · SystemVerilog"]
    sim["기능 검증 · Verilator"]
    syn["논리 합성 · Yosys"]
    review{"결과와 로그 확인"}
    phy["배치·배선 · OpenROAD"]
    rtl --> sim --> syn --> review
    review -->|검증과 합성 통과| phy
    review -. "실패 원인 수정 후 재실행" .-> rtl
    classDef design fill:#153e38,stroke:#49bca8,color:#f5fffc
    classDef run fill:#232b2f,stroke:#8aa4a1,color:#f7faf9
    classDef decision fill:#654512,stroke:#d5a745,color:#fff8e8
    class rtl,phy design
    class sim,syn run
    class review decision
```

| 단계 | 확인할 결과 |
| :--- | :--- |
| **기능 검증** | 테스트 결과와 파형을 보고 기대한 출력과 일치하는지 확인 |
| **논리 합성** | 넷리스트 생성 여부와 셀 수 확인 |
| **물리 설계** | 배치·배선 후 타이밍 여유와 레이아웃 확인 |

## Linux 명령 모음

<details>
<summary><strong>경로 이동과 매뉴얼</strong></summary>

| 필요한 작업 | 명령·키 |
| :--- | :--- |
| 현재 위치 확인 / 폴더 이동 | `pwd` / `cd DIR` |
| 홈 / 상위 / 직전 경로 이동 | `cd ~` / `cd ..` / `cd -` |
| 절대 경로 / 현재·상위 기준 상대 경로 | `/path` / `./path` · `../path` |
| 숨김 항목까지 상세 목록 보기 | `ls -al DIR` |
| 명령 매뉴얼 열기 | `man CMD` |
| 터미널 화면 정리 | `clear`. 파일과 셸 명령 기록은 그대로 남습니다. |

</details>

<details>
<summary><strong>설계 파일 만들기·복사·삭제</strong></summary>

| 필요한 작업 | 명령 |
| :--- | :--- |
| 빈 파일 / 중첩 폴더 만들기 | `touch a.txt` / `mkdir -p a/b` |
| 파일 / 폴더 복사 | `cp SRC DST` / `cp -r DIR DST` |
| 파일 옮기기 또는 이름 바꾸기 | `mv SRC DST` |
| 파일 / 폴더와 그 내용 삭제 | `rm FILE` / `rm -r DIR` |

> [!CAUTION]
> `rm`으로 삭제한 항목은 휴지통으로 이동하지 않습니다. 실행 전에 현재 경로와 삭제 대상을 확인합니다.

</details>

<details>
<summary><strong>로그 읽기·검색·실시간 확인</strong></summary>

| 필요한 작업 | 명령·키 |
| :--- | :--- |
| 전체 출력 / 페이지 단위로 읽기 | `cat FILE` / `less FILE` |
| 처음 / 마지막 10줄 보기 | `head -n 10 FILE` / `tail -n 10 FILE` |
| 새로 추가되는 로그 보기 | `tail -f LOG`. `Ctrl+C`로 종료합니다. |
| `less` 탐색 | `Space` 다음 화면, `b` 이전 화면, `/단어` 검색, `n` 다음 검색 결과, `q` 종료. `man`이 `less`를 쓰면 같은 키를 쓸 수 있습니다. |

</details>

---

[Verilator](https://verilator.org/) · [Yosys](https://yosyshq.readthedocs.io/projects/yosys/en/latest/) · [OpenROAD Flow](https://openroad-flow-scripts.readthedocs.io/en/latest/user/UserGuide.html)
