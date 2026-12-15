# Dongbaek-gil · 동백길

<p align="center">
  <img src="assets/01-feed.jpg" alt="동백길 피드 화면" width="24%">
  <img src="assets/02-itinerary.png" alt="자동으로 짜인 여행 시간표" width="24%">
  <img src="assets/03-payment.png" alt="결제 확인 화면" width="24%">
  <img src="assets/04-reward.png" alt="지갑의 받은 보상 목록" width="24%">
</p>

**다녀온 사람의 글을 담으면 부산 여행 일정이 되고, 그 가게에서 결제하면 글을 올린 사람이 1%를 받는 모바일 웹 앱입니다.**

[웹에서 동백길 써 보기](https://dongbaek-gil.vercel.app) (폰 Chrome 기준으로 만들었습니다)

> 해커톤 출품용 시제품입니다. 부산시나 한국관광공사의 공식 서비스가 아닙니다. 솔라나 테스트 네트워크(devnet)의 데모 토큰으로만 동작하며, 실제 가게와 연결되어 있지 않고 실제 돈은 오가지 않습니다.

## 서비스 소개

여행 한 번을 준비하려면 앱을 여러 번 오갑니다. SNS에서 가고 싶은 곳을 보고, 지도 앱에서 이름을 다시 검색해 저장하고, 메모장에서 순서와 시간을 손으로 맞춥니다. 본 곳과 갈 곳이 이어지지 않습니다. 동백길은 이 과정을 한 앱에서 잇습니다.

- **본다:** 다녀온 사람이 올린 부산의 가게와 장소를 피드에서 봅니다. 최신·많이 담은·많이 다녀간·많이 공유한 순으로 볼 수 있습니다.
- **담는다:** 책갈피 하나로 폴더에 담습니다. 이름을 다시 검색하거나 입력하지 않습니다. 여정 전체를 담을 수도 있습니다.
- **일정이 된다:** 가는 날과 며칠인지만 정하면, 담은 곳들이 이동 시간까지 들어간 시간표로 바뀝니다. 순서 바꾸기, 다른 날로 옮기기, 빼기, 머무는 시간 바꾸기로 고칠 수 있습니다.
- **결제한다:** 시간표의 가게 카드에서 가게 QR을 찍고 데모 원화로 결제합니다. 결제한 곳은 "다녀옴"으로 표시됩니다.
- **받는다:** 그곳을 올린 사람에게 결제액의 1%가 갑니다. 15,000원을 결제하면 150원입니다. 올린 사람도 그 가게에서 결제한 적이 있어야 하고, 가게가 보상에 참여해야 합니다.
- **추천과 등급:** 다녀온 사람만 동백꽃(추천)을 줄 수 있고, 받은 추천 수로 올린 사람의 등급(새싹 → 길잡이 → 부산통)이 오릅니다.

가게는 손님이 실제로 와서 결제한 뒤에만 1%를 내고, 글을 올린 사람은 누군가 그 글을 보고 가서 결제했을 때 보상을 받도록 설계했습니다.

## 제가 맡은 일

기획, 디자인, 풀스택 개발을 혼자 했습니다.

- **패스키 가입과 지갑:** Privy 임베디드 지갑으로, 지문·얼굴 인증만으로 가입하면 솔라나 지갑이 생기게 했습니다. 비밀번호, 지갑 앱, 씨앗 문구(시드)가 없습니다. 카카오톡 인앱 브라우저에서는 패스키 가입이 실패하므로, 이를 알아채고 기본 브라우저로 열도록 안내합니다.
- **수수료 대납 서버:** 서버 계정이 거래 수수료를 내도록 구성해, 사용자 지갑에 SOL이 0이어도 결제할 수 있게 했습니다.
- **결제 한 건 = 거래 한 건:** 가게로 가는 돈, 글을 올린 사람에게 가는 1% 보상, 메모(가게·글·여행 번호)를 한 거래에 묶었습니다. 둘 다 되거나 둘 다 안 됩니다.
- **등급 토큰:** 새싹·길잡이·부산통 세 등급을 Token-2022의 넘길 수 없는(non-transferable) 토큰으로 만들었습니다.
- **자동 여행 짜기:** 담은 곳을 날짜 수에 고르게 나누고, 가까운 곳끼리 같은 날로 묶고, 도착 시각과 영업시간을 보고 순서를 정합니다. 닫혀 있는 때에 놓인 곳은 카드에 알립니다.
- **지도와 QR 결제 흐름:** 카카오맵으로 여정과 장소를 보여 주고, 폰 카메라로 가게 QR을 읽어 결제 화면으로 이어지게 했습니다.
- **데이터:** 데이터베이스는 Supabase를 쓰고, 장소의 이름·좌표·사진은 한국관광공사 국문 관광정보 서비스(KorService2)에서 가져왔습니다.

## 솔라나를 쓰는 곳

모두 **devnet**(테스트 네트워크)입니다.

| 쓰는 곳 | 내용 |
|---|---|
| 패스키 지갑 | Privy의 임베디드 지갑입니다. 패스키로 가입하면 솔라나 지갑이 생기고, 사용자는 씨앗 문구를 다루지 않습니다. |
| 수수료 대납 | 서버 계정이 거래 수수료를 냅니다. 사용자 지갑에는 SOL이 0이어도 됩니다. |
| 데모 원화 | SPL 토큰입니다(소수 자리 0). 가입하면 100,000원이 들어옵니다. 꺼낼 수 없는 데모용 돈입니다. |
| 결제 한 건 = 거래 한 건 | 한 거래 안에 가게로 가는 돈, 그곳을 올린 사람에게 가는 1% 보상, 메모가 함께 들어갑니다. |
| 등급 토큰 | 새싹·길잡이·부산통 세 가지입니다. Token-2022의 넘길 수 없는 토큰입니다. |

### 실제로 확인한 것

2026년 11월 말~12월 초에 확인했습니다. 아래 거래는 Solana Explorer에서 누구나 볼 수 있습니다.

- **패스키 가입과 지갑 생성:** 컴퓨터 Chrome과 안드로이드 폰 Chrome에서 됐습니다. 다시 로그인해도 같은 지갑 주소입니다.
- **수수료 대납 거래:** 서명자는 서버와 사용자 둘이고, 사용자 SOL은 0입니다. [거래 보기](https://explorer.solana.com/tx/4M6RQDz1KtUx4v1NTrEcerA5BZbahKT7X2jkEtAs9G2pkc3fWpTitCYMqiUp23CPCCv3SkriAHvHFxbLCsdDEbm4?cluster=devnet)
- **폰의 패스키 지갑으로 한 결제:** 15,000원 결제가 한 거래 안에서 가게 14,850원, 원작자 150원(1%), 메모로 나뉘었습니다. 승인 버튼부터 완료 화면까지 3초 안쪽이었습니다(사람이 잰 시간). [거래 보기](https://explorer.solana.com/tx/13MuU8YYJF8cg5wDs6DCcX9yW6fubxwsFotRB7gkMtYNTAiAHGv8M2dkhNoduG9unLVyyMyZJ1Dad2hpFTK2ZP9?cluster=devnet)
- **두 번째 폰에서 한 결제:** 8,000원 결제의 보상 80원이 올린 사람의 폰 지갑에 보였습니다. [거래 보기](https://explorer.solana.com/tx/4z44dNogtVjF2WwgVYkjWtyhAErid1Q7r6V8yDgPc2KDkxj8znZyfRdPRC7g4Esgm8LYp7S14UVe8B6qsiT8XEej?cluster=devnet)
- **폰 카메라로 QR 읽고 결제:** 안드로이드 Chrome에서 됐습니다.

<p align="center">
  <img src="assets/05-devnet-transaction.png" alt="Solana Explorer에 보이는 8,000원 결제의 토큰 잔액 변화: 손님 -8000, 가게 +7920, 글을 올린 사람 +80" width="60%">
</p>

<p align="center"><sub>8,000원 결제 한 건의 토큰 잔액 변화 (Solana Explorer, devnet): 손님 −8,000 · 가게 +7,920 · 글을 올린 사람 +80</sub></p>

### 아직 확인하지 못한 것

- 아이폰 Safari와 삼성 인터넷에서의 패스키 가입과 QR 읽기
- 등급이 오를 때 등급 토큰이 지갑에 실제로 발급되는 장면
- 완전히 새 패스키로 처음 가입하는 경로(지갑 생성 포함)의 재확인

## 기술 구성

`Next.js 16` · `React 19` · `TypeScript` · `Tailwind CSS 4` · `Privy` · `@solana/kit` · `@solana/web3.js` · `@solana/spl-token` · `Token-2022` · `Supabase` · `Kakao Maps` · `Vitest`

## 보안 및 소스 공개 범위

이 저장소는 채용·포트폴리오용 공개 쇼케이스입니다. 서버가 거래 수수료를 대신 내는 구조여서 실제 앱 저장소는 비공개로 둡니다. 제품 소스 코드, API 구현, 데이터베이스 스키마, 배포 비밀값은 여기에 포함하지 않습니다.

피드의 예시 글을 쓴 사람들은 데모용 가상 인물이며, 예시 글의 담은 수·추천 수·다녀간 수에는 데모용 예시 숫자가 섞여 있습니다. 화면 속 장소 사진은 한국관광공사 국문 관광정보 서비스에서 가져온 것입니다(공공누리).

---

## English

**Dongbaek-gil turns places other travelers have posted into your own Busan itinerary, and sends 1% of each payment back to the person who posted the place.**

Users sign up with a passkey and get an embedded Solana wallet with no seed phrase or wallet app. A server fee payer covers transaction fees, so users need no SOL. Each payment is a single transaction that carries the transfer to the shop, the 1% reward to the original poster, and a memo. Contributor tiers are Token-2022 non-transferable tokens. Saved places are scheduled automatically by distance and opening hours.

This is a solo-built hackathon prototype running on Solana devnet with demo tokens. No real money moves, the shops are not actually connected, and it is not an official service of Busan City or the Korea Tourism Organization. The devnet transactions linked above are publicly verifiable.

This public repository is a portfolio showcase only. Production source code, API implementation, database schema and deployment secrets are kept private.

© 2026 Hyeonjeong Jang. All rights reserved.
