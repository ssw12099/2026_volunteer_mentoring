# 2026 초등학생 C언어 멘토링

초등학생을 대상으로 C언어 멘토링 봉사를 진행합니다. 변수, 조건문, 반복문, 배열을 작은 게임에 적용해 봅니다.

이 저장소는 주차별 수업 자료와 수업을 어떻게 설계했는지 보여주는 멘토링 포트폴리오입니다.

## 수업 진행 방식

Zoom으로 주 1회, 두 교시 수업을 진행합니다. 제가 PPT를 화면 공유하고 학생과 한 장씩 함께 봅니다.

- **개념 설명** · 그림과 짧은 예제로 개념을 설명합니다.
- **실습** · 학생이 PPT의 예제와 실습 코드를 [Programiz C Online Compiler](https://www.programiz.com/c-programming/online-compiler/)에 직접 입력해 실행합니다.
- **긴 코드** · 제가 PPT에서 코드를 복사해 Zoom 채팅으로 보내면 학생이 컴파일러에 붙여넣고 실습을 이어갑니다.

수업에 필요한 예제와 실습 코드는 PPT 한 벌에 담습니다. 문제를 풀어 본 뒤에는 다음 슬라이드의 정답과 실행 결과를 함께 확인합니다.

## 9주차 · 배열과 부스터 레이스

배열을 자동차마다 이동 거리를 기록하는 칸막이 보관함에 비유한 수업을 준비했습니다. 먼저 그림으로 자동차 번호와 배열 칸 번호를 구분합니다.

실습에서는 반복문으로 모든 자동차의 거리를 바꾸고, 선택한 자동차에만 부스터를 주는 코드를 작성합니다. 개념 설명부터 단계별 문제와 정답까지 18장에 담았습니다.

## 10주차 · 챗GPT 활용 특강

C언어 진도를 한 주 쉬고, 챗GPT에게 질문하고 이어서 부탁하는 방법을 화면 공유로 소개합니다. 학생이 먼저 만들고 싶은 게임을 고릅니다. 멘토는 게임의 주인공·조작·목표를 함께 구체화한 뒤 VS Code에서 AI의 도움으로 첫 장면부터 구현하고, 기능 하나마다 실행 결과를 확인합니다. [특강 구성과 수업 자료](weeks/10/README.md)를 참고합니다. 수업 실시 여부와 결과는 아직 기록되지 않았습니다.

## VS Code에서 10주차 게임 개발

10주차 특강의 게임 파일은 [development/](development/)에 저장합니다. 저장소를 복제한 뒤 VS Code에서 `development` 폴더만 열면 새 프로젝트처럼 시작할 수 있습니다. 현재는 폴더 유지를 위한 `.gitkeep` 외에 게임 코드가 없습니다. 학생이 원하는 게임을 정한 후 이 안에 첫 파일을 만듭니다.

처음 한 번은 Windows PowerShell에서 원하는 작업 위치로 이동한 다음 실행합니다. PR #9가 병합되기 전에는 아래 브랜치를 사용하고, 병합된 뒤 새로 복제할 때는 `--branch week10-pptx-and-week-label`을 생략하면 됩니다.

```powershell
git clone --branch week10-pptx-and-week-label https://github.com/ssw12099/2026_volunteer_mentoring.git
```

VS Code의 **파일 → 폴더 열기**에서 복제된 `2026_volunteer_mentoring/development`를 선택합니다. 터미널에서 `git status`를 실행해 부모 저장소의 브랜치가 보이는지 확인합니다. VS Code의 소스 제어에 저장소가 안 보이면 설정에서 `Git: Open Repository In Parent Folders`를 `always`로 바꾸거나 저장소 최상위 폴더를 열어 주세요. 수업 후에는 `development`에서 `git add .`, `git commit -m "10주차 학생 선택 게임 실습"`, `git push`로 저장합니다.

## 주차별 자료

| 주차 | 주제 | 자료 |
| --- | --- | --- |
| 1주차 | 변수와 출력 | [수업 PPT](weeks/01/C%EC%96%B8%EC%96%B4_%EB%A9%98%ED%86%A0%EB%A7%81_1%ED%9A%8C%EC%B0%A8_%EC%88%98%EC%97%85%EC%9E%90%EB%A3%8C%281%29.pptx) |
| 2주차 | 입력과 조건 | [수업 PPT](weeks/02/C%EC%96%B8%EC%96%B4_2%ED%9A%8C%EC%B0%A8_%ED%95%99%EC%8A%B5%EC%9E%90%EC%9A%A9_%EC%9B%B9%EC%BB%B4%ED%8C%8C%EC%9D%BC%EB%9F%AC_%EC%88%98%EC%97%85%EC%9E%90%EB%A3%8C%20%281%29.pptx) |
| 3주차 | for 반복문 | [수업 PPT](weeks/03/C%EC%96%B8%EC%96%B4_3%ED%9A%8C%EC%B0%A8_for%EB%AC%B8_%EB%B0%98%EB%B3%B5%EB%AC%B8_90%EB%B6%84_%EC%88%98%EC%97%85%EC%9E%90%EB%A3%8C.pptx) |
| 4주차 | while 반복문 | [수업 PPT](weeks/04/C%EC%96%B8%EC%96%B4_4%ED%9A%8C%EC%B0%A8_while%EB%AC%B8_%EB%B0%98%EB%B3%B5%EC%A0%9C%EC%96%B4_90%EB%B6%84_%EC%88%98%EC%97%85%EC%9E%90%EB%A3%8C.pptx) |
| 5주차 | 중첩 반복과 패턴 | [수업 PPT](weeks/05/C%EC%96%B8%EC%96%B4_5%ED%9A%8C%EC%B0%A8_%EC%A4%91%EC%B2%A9%EB%B0%98%EB%B3%B5%EB%AC%B8_%ED%8C%A8%ED%84%B4_90%EB%B6%84_%EC%88%98%EC%97%85%EC%9E%90%EB%A3%8C.pptx) |
| 6주차 | 별 피라미드와 반복문 | [수업 PPT](weeks/06/C%EC%96%B8%EC%96%B4_6%ED%9A%8C%EC%B0%A8_%EB%B3%84%ED%94%BC%EB%9D%BC%EB%AF%B8%EB%93%9C_%EB%B0%98%EB%B3%B5%EB%AC%B8_90%EB%B6%84_%EC%88%98%EC%97%85%EC%9E%90%EB%A3%8C%20%281%29.pptx) |
| 7주차 | 반복문 복습 | [수업 PPT](weeks/07/C%EC%96%B8%EC%96%B4_7%ED%9A%8C%EC%B0%A8_%ED%95%9C%EB%8B%AC%EB%A7%8C%EC%9D%98_%EB%B3%B5%EC%8A%B5_%EB%B0%98%EB%B3%B5%EB%AC%B8_90%EB%B6%84_%EC%88%98%EC%97%85%EC%9E%90%EB%A3%8C%283%29.pptx) · [몬스터 잡기 보충 PPT](weeks/07/extras/C%EC%96%B8%EC%96%B4_%EC%B6%94%EA%B0%80%EC%8B%A4%EC%8A%B5_%EB%AA%AC%EC%8A%A4%ED%84%B0%EC%9E%A1%EA%B8%B0%EA%B2%8C%EC%9E%84_PPT%282%29.pptx) |
| 8주차 | 보물 동굴 탈출 | [수업 PPT](weeks/08/C%EC%96%B8%EC%96%B4_8%ED%9A%8C%EC%B0%A8_%EB%B3%B4%EB%AC%BC%EB%8F%99%EA%B5%B4%ED%83%88%EC%B6%9C_%EC%8B%9C%EA%B0%81%EC%9E%90%EB%A3%8C%EB%B3%B4%EA%B0%95.pptx) |
| 9주차 | 배열과 부스터 레이스 | [수업 PPT](weeks/09/C%EC%96%B8%EC%96%B4_9%EC%A3%BC%EC%B0%A8_%EB%B0%B0%EC%97%B4%EA%B3%BC_%EB%B6%80%EC%8A%A4%ED%84%B0%EB%A0%88%EC%9D%B4%EC%8A%A4.pptx) · [기존 연습용 코드](weeks/09/practice/) |
| 10주차 특강 | 챗GPT 소개와 학생이 고른 게임 만들기 | [수업 PPT](weeks/10/10%EC%A3%BC%EC%B0%A8_%EC%B1%97GPT%EC%99%80_%EB%82%B4%EA%B0%80_%EA%B3%A0%EB%A5%B8_%EA%B2%8C%EC%9E%84_%EB%A7%8C%EB%93%A4%EA%B8%B0.pptx) · [특강 안내](weeks/10/README.md) |

수업 자료는 `weeks/NN/`에, 보충 활동은 해당 주차의 `extras/`에 둡니다.

다음 회차를 준비할 때는 [수업 인수인계 로그](mentoring_log.md)를 참고합니다.
