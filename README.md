# Qwen으로 한글 문서 서식 정리하기

기준 HWP/HWPX와 대상 문서를 지정하면 Qwen Code가 서식 매핑을 제안합니다. 사용자가 적용을 승인하면 Qwen이 기존 Python 엔진을 실행하고, 엔진은 대상 문서와 같은 폴더에 별도의 `_정리본`을 저장합니다.

## 시작하기

Windows에 한컴오피스 한글과 Python이 필요합니다. Qwen으로 작업하려면 Qwen Code도 설치합니다. 저장소 루트에서 의존성을 설치한 후 Qwen을 실행합니다. [Qwen Code 사용법](참고/Qwen_Code_사용법.md)

```powershell
python -m pip install -r requirements.txt
qwen
```

사용할 기준·대상 파일은 직접 지정합니다. `/hwp-style-matching`으로 시작하면 Qwen이 분석 자료와 검토용 매핑을 작성합니다. GUI를 여는 명령은 `python "program/표정리.py"`입니다.

## 기존 YAML 방식

`python "표정리.py"`로 기존 작업창을 엽니다. 이 방식은 루트의 `서식규칙.yaml`을 사용해 표 안 글자 서식, 표 위치, 표·그림틀 캡션을 적용합니다. 표준 스타일 불러오기와 테스트 방법은 워크스루에 정리했습니다. [기존 YAML 방식](참고/walkthrough.md#기존-yaml-방식)

## 프로젝트 문서

- [시스템 구조 계획서](참고/Qwen_HWP_시스템_구조_계획서.md)
- [프로그램 실행과 처리 흐름](참고/walkthrough.md)
- [한글 서식 판단 지침](AI_서식판단지침.md)
