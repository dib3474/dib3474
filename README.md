# dib3474

사용하기 쉬운 웹 화면을 만드는 일과 AI 기능을 실제 서비스에 연결하는 데 관심이 있습니다.<br>
부산대학교 정보컴퓨터공학부에 재학 중이며 주로 React와 TypeScript로 개발합니다.

- [포트폴리오](https://dib3474.github.io/)
- [이력서 PDF](https://dib3474.github.io/resume.pdf)
- [이메일](mailto:dib3474@gmail.com)

## 대표 프로젝트

### [FestaPick](https://github.com/dib3474/Team14_FE)

취향에 맞는 축제를 추천받고 축제별 채팅과 리뷰로 정보를 나누는 서비스

- 역할: 프론트엔드 개발
  - 화면마다 따로 맺던 채팅 연결을 하나로 합치고, 연결이 끊기면 다시 연결해 보던 채팅방을 자동으로 재구독하도록 구현
  - 지난 메시지 이어 불러오기, 중복 메시지 제거, 읽음 처리 구현
  - 축제 목록 무한 스크롤과 마이페이지 구현, 주요 화면 4개와 공용 컴포넌트 테스트 작성
- 기술: React, TypeScript, TanStack Query, Tailwind CSS, WebSocket(STOMP), Vitest

### [부산커리어](https://github.com/ai-maestro-team7/ai-maestro-team7)

부산 청년이 채용공고와 청년정책을 찾고 모의면접까지 준비하는 AI 취업 멘토링 서비스

- 역할: 프론트엔드 초기 구축, 파트 간 데이터 계약, 화면 CI/CD
  - Next.js 프로젝트와 디자인 시스템을 구성하고 Figma 시안을 화면으로 구현
  - 파트끼리 주고받는 데이터 7종의 형식을 JSON Schema로 정하고, 형식이 어긋나면 실패하는 테스트 작성
  - 린트, 타입 검사, 빌드를 통과해야 S3와 CloudFront에 배포되도록 GitHub Actions 구성
  - 채용공고를 붙여넣거나 PDF로 올리면 그 공고에 맞춰 모의면접 질문을 만들도록 화면과 API 연결
- 기술: Next.js, React, TypeScript, Tailwind CSS

### [FarmBroker](https://github.com/PNU-2026-AI-Hackathon/pnuai-b-06-bomdongmarket)

도심 유휴공간을 스마트팜으로 바꾸려는 공간 제공자, 도심 농부, 소비자를 잇는 중개 플랫폼

- 역할: 개발 총괄, 프론트엔드 초기 구축, CI/CD
  - 공용 컴포넌트와 디자인 토큰을 만들어 전체 화면에 적용하고 로그인, 공간, 매칭 API 연동
  - 지도 화면의 무한 재렌더링을 고치고, 검색어 입력마다 나가던 요청을 디바운스로 줄임
  - 채팅 WebSocket 연결을 단기 티켓으로 인증하도록 프론트엔드와 백엔드 수정
  - 검증을 통과한 코드만 Vercel과 Render에 배포되도록 GitHub Actions 구성
- 기술: React, TypeScript, Tailwind CSS

### [CrewMate](https://github.com/dib3474/CrewMate)

건설 현장에 필요한 인력을 AI가 추천하고 인력사무소가 검토해 배정하는 서비스

- 역할: AI 추천 Agent 개발, 보고서 인용 검증
  - 인력 요청 조건과 대기 중인 근로자 정보를 조회해 작업조를 추천하는 Agent와 추천 결과 검증 코드 구현
  - 보고서의 인용을 실제 검색 결과와 대조해, 검색되지 않은 문서나 공식 출처가 아닌 주소가 있으면 거부하도록 구현
  - 오래 걸리는 추천과 보고서 생성을 비동기로 전환하고, Knowledge Base 생성과 동기화를 스크립트로 자동화
- 기술: Python, Strands Agents, Amazon Bedrock Knowledge Bases, DynamoDB

## 기술 스택

| 분야 | 기술 |
|:---|:---|
| 프론트엔드 | React, TypeScript, Next.js, Tailwind CSS, TanStack Query, Zustand |
| 테스트 및 배포 | Vitest, Testing Library, Jest, MSW, AWS S3, CloudFront |
| AI 및 백엔드 | Python, AWS Lambda, Bedrock Knowledge Bases, DynamoDB, Strands Agents |

## 활동

- 카카오테크캠퍼스 3기 프론트엔드 과정 (2025.04 ~ 2025.11)
- 알고리즘 동아리 PULSE (2022년 하반기 ~ 현재): 스터디 조장, 2026년 AIPS 대회 문제 출제 및 대회 시스템 제작

## 수상

- AWS X PNU AI 마에스트로 해커톤 우수상(3위): 부산커리어
- PNU 창의융합 AI 해커톤 우수상(3위): FarmBroker
- AWS Cloud AI PBL 우수상(2위): CrewMate
- 카카오테크캠퍼스 3기 프론트엔드 과정 우수상(2위): FestaPick
- PNU AI Booster 우수상(1위)

## 자격증

- SQLD
- ADsP
