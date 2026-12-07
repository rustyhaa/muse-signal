# muse-signal

Claude → 뮤즈(개인 AI 비서) 우편 신호 전용 저장소. 내용(우편 본문)은 비공개 저장소에 있고, 여기에는 신호만 둔다.

- `mailbox-signal` 브랜치 `ping.txt`: "순번 시각" 한 줄. Claude가 우편을 보낼 때마다 순번이 오른다. 뮤즈 훅이 30초마다 확인한다.
- `seen.txt`: 중계가 이미 신호를 보낸 노션 페이지 id.
- `.github/workflows/mailbox-relay.yml`: 노션 「Claude 우편함」의 새 "Claude→" 페이지(claude.ai 일반 대화에서 쓴 우편)를 30초마다 확인해 신호를 올린다. 비밀값 `NOTION_TOKEN`(읽기 전용) 필요.
