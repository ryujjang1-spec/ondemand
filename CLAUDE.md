# CLAUDE.md

Claude가 이 저장소에서 작업할 때 따르는 규칙.

## Claude 문서·스킬 작성 규칙

- 스킬(`SKILL.md`)이나 Claude·AI가 읽는 문서를 만들거나 고칠 때는 [.claude/standards/SKILL_RULES.md](.claude/standards/SKILL_RULES.md)를 따른다.
- 문서 작업 끝에 `python3 .claude/standards/check_docs.py`를 실행하고 오류가 0건이 될 때까지 고친다. 목차는 `--fix`로 자동 갱신한다.

## 단어 사용 규칙 (2026-12-16 지정)

- 서비스 화면·문구·문서에 "사람·인간·휴먼"을 쓰지 않는다. 이 단어는 문학·사회문제를 다룰 때만 쓴다. <!-- 단어규칙:예외 -->
- 기업용 기능: "담당자", "승인자"처럼 업무를 맡거나 책임지는 역할 이름으로 쓴다.
- 일반 고객용 기능: "고객님", "사용자님", "OOO 님"으로 쓴다.
- 자세한 표와 예외: [.claude/standards/SKILL_RULES.md](.claude/standards/SKILL_RULES.md) 2장. 확인: `python3 .claude/standards/check_docs.py --words`
