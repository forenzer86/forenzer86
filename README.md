# 포렌져 · Forenzer

> 로그는 사실을 남기고, 판단은 사람이 합니다.

안녕하세요. 보안과 감사 일을 16년쯤 해 왔고, 지금은 기업에서 IT감사팀장으로 일하고 있습니다.
하루의 대부분은 "이 통제가 실제로 돌아가고 있는가", "이 로그를 근거로 어디까지 말할 수 있는가"를
확인하는 데 쓰입니다. 그러다 보니 자연스럽게 증거를 다루는 일, 즉 디지털 포렌식과 내부조사 쪽으로
발이 깊이 들어갔습니다.

여기에는 그 일을 하면서 손으로 반복하던 것들을 조금씩 코드로 옮긴 것과, 같은 고민을 글로 남긴
링크를 모아 두었습니다. 화려한 도구보다, 현장에서 한 번이라도 써 보고 결과를 설명할 수 있는 것을
만들려 합니다.

## 요즘 붙잡고 있는 것들

**IT 감사와 내부통제.** 통제는 문서에 있는 것이 아니라 실제로 작동할 때만 통제입니다. 설계가
훌륭해도 예외 처리 한 줄에서 무너지는 경우를 자주 봅니다. 그 간극을 어떻게 증거로 남길지가
늘 숙제입니다.

**디지털 포렌식과 사고 대응.** 수사 포렌식과 기업 감사 포렌식은 같은 도구를 쓰지만 묻는 질문이
다릅니다. 후자는 대개 "무슨 일이 있었나"보다 "이 판단을 회사가 설명할 수 있나"에 가깝습니다.
수집 순서와 보관 이력이 없으면 기술적으로 맞는 분석도 근거로 쓰기 어렵다는 점을 계속 확인하게 됩니다.

**AI 거버넌스와 보안.** AI를 쓰지 않을 수는 없게 되었는데, 그렇다고 통제 없이 들일 수도 없습니다.
모델 자체보다 그 주변의 데이터 흐름, 접근 권한, 사람의 승인 지점에서 문제가 생기는 걸 봅니다.
현업의 현실을 무시한 원칙은 지켜지지 않는다는 쪽에 가까운 생각을 갖고 있습니다.

**클라우드와 SaaS 감사.** 자산의 경계가 흐려지면서 "무엇을 소유했는가" 대신 "무엇에 접근할 수
있는가"를 봐야 하는 일이 늘었습니다. 테넌트 설정 하나, 앱 동의 한 건이 곧 통제의 구멍이 됩니다.

## 공개한 도구

### [forenzer-dfir-toolkit](https://github.com/forenzer86/forenzer-dfir-toolkit)

감사 현장에서 매번 손으로 하던 확인 작업을 작은 CLI로 옮긴 저장소입니다. 외부 패키지 없이
Python 표준 라이브러리만으로 돌아가고, 결과를 JSON·CSV·Markdown으로 남기며 종료 코드로
성공·차이·오류를 구분합니다.

```bash
python3 -m forenzer_dfir.hash_manifest create ./evidence -o manifest.json
python3 -m forenzer_dfir.hash_manifest verify manifest.json
python3 -m forenzer_dfir.ioc_scanner ./logs --format markdown --mask-private -o ioc.md
```

들어 있는 것은 다섯 가지입니다. 파일 목록을 해시로 남기고 나중에 대조하는 `hash_manifest`,
흩어진 시각을 한 줄로 세우는 `timeline_builder`, 로그에서 다시 찾아볼 값만 뽑는 `ioc_scanner`,
M365 감사 로그에서 먼저 볼 이벤트를 추리는 `m365_audit_triage`, 메일 한 통의 헤더와 첨부가
스스로 말하는 것을 꺼내는 `email_forensics`.

도구는 판단을 대신하지 않습니다. 대량 다운로드는 백업 클라이언트도 하고, 사설 IP는 대개 정상
자산입니다. 남는 것은 "사람이 먼저 볼 자리"와 그 근거입니다.

## 글 쓰는 곳

도구를 만들며 들었던 생각, 현장에서 마주친 질문들은 글로도 남기고 있습니다.

- 브런치 — <https://brunch.co.kr/@forenzer>
- 네이버 블로그 — <https://blog.naver.com/tnalsrla2002>
- 유튜브 — <https://www.youtube.com/@forenzer>

## English

Sixteen years in security, IT audit and digital forensics, now leading an IT audit team.
I publish small, dependency-free Python tools for corporate forensics and audit triage, and
write about evidence, internal control, and AI governance in practice.

---

이 저장소에 올린 코드와 글은 개인적인 기록이며, 특정 회사나 사건에 관한 내용은 담고 있지 않습니다.
