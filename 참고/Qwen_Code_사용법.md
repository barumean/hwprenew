# Qwen Code로 한글 서식 정리하기

## 시작하기

1. 한컴오피스 한글이 설치된 Windows에서 이 프로젝트의 루트를 엽니다. Python 의존성이 빠져 있으면 `python -m pip install -r requirements.txt`로 준비합니다.
2. Qwen Code가 설치되어 있으면 터미널에서 `qwen`을 실행합니다. 처음이면 [Qwen Code 설치 및 시작 안내](https://qwenlm.github.io/qwen-code-docs/en/users/quickstart/)를 따릅니다.
3. `/skills`에 `hwp-style-matching`이 표시되는지 확인합니다. 일반 문장으로 요청하거나 `/hwp-style-matching`으로 직접 시작할 수 있습니다. [Qwen Code 스킬 문서](https://qwenlm.github.io/qwen-code-docs/en/users/features/skills/)

## 첫 요청 예시

```text
/hwp-style-matching Use "작업폴더/기준.hwp" as the reference and "작업폴더/대상.hwp" as the target.
Generate the analysis package and prepare the mapping JSON for full review.
Report uncertain mappings and proposed table and figure changes in Korean.
Wait for my approval before applying the mapping.
```

예시의 파일명을 실제 경로로 바꿉니다. 적용할 매핑과 범위를 승인하면 Qwen이 기존 엔진을 호출하고 대상과 같은 폴더에서 `_정리본`을 확인합니다. 본문과 바탕쪽 텍스트가 다르면 엔진이 결과를 확정하지 않습니다.

외부 모델을 연결하면 Qwen이 읽는 분석 패키지의 문서 발췌나 경로가 모델 요청에 포함될 수 있습니다. 외부 전송이 허용되지 않는 문서는 PC에서 추론하는 모델을 연결한 뒤 진행합니다. [Qwen Code 모델 공급자 설정](https://qwenlm.github.io/qwen-code-docs/en/users/configuration/model-providers/)
