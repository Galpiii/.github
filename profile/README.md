
<div align="center">

<img src="./assets/logo.png" width="100" alt="갈피 로고" />

# 갈피 (Galpi)

**프로젝트의 갈피를 잡다.**

기능명세서와 GitHub PR을 연결하는 프로젝트 분석 도구

🏆 **성공회대학교 제17회 IT 경진대회 은상**

**2026.07.20 ~ 2026.10.07**

[서비스 시연 영상](https://www.youtube.com/watch?v=s62BR1dwsz4) · [Frontend](https://github.com/Galpiii/frontend) · [Backend](https://github.com/Galpiii/backend)

</div>

<br>

## 📖 프로젝트 소개

**갈피**는 GitHub에 흩어진 개발 기록을 분석하여 프로젝트를 기능 단위로 파악할 수 있도록 돕는 서비스입니다.

여러 GitHub 저장소의 Pull Request를 수집하고 AI를 활용해 작업 내용을 요약합니다. 기능명세서를 업로드하면 문서에 정의된 기능과 세부 요구사항을 추출하고, 각 기능과 관련된 PR 및 연결 근거를 제공합니다.

흩어진 개발 기록을 하나의 프로젝트 맥락으로 재구성하여 개발자가 자신의 작업을 돌아보고, 새로운 프로젝트를 이해하며, 개발 과정의 흐름을 파악할 수 있도록 돕습니다.

<br>

## 💡 개발 배경

개발 프로젝트에는 수많은 Pull Request, Commit, 코드, 문서가 남습니다.

하지만 개발 기록이 존재한다는 것과 해당 기록을 통해 프로젝트를 빠르게 이해할 수 있다는 것은 다른 문제입니다.

| 상황 | 문제점 |
| :--- | :--- |
| 과거 프로젝트 회고 및 포트폴리오 작성 | 시간이 지나 자신이 구현했던 기능과 작업 내용을 다시 파악하기 어렵습니다. |
| 신규 팀원의 프로젝트 온보딩 | 기존 프로젝트의 기능과 개발 흐름을 이해하기 위해 많은 시간이 소요됩니다. |
| 제3자의 프로젝트 분석 및 평가 | 프로젝트에 대한 사전 지식 없이 기능명세서와 실제 개발 기록을 직접 비교해야 합니다. |

이러한 상황에서는 공통적으로 흩어진 개발 기록을 프로젝트의 기능이라는 관점에서 다시 이해해야 합니다.

갈피는 이러한 문제를 해결하기 위해 **기능명세서와 GitHub 개발 기록을 연결하고, 기능 단위의 프로젝트 맥락을 제공합니다.**

<br>

## ✨ 주요 기능

### 01. GitHub 연동 및 프로젝트 관리

- GitHub 계정을 활용한 로그인
- 개인 및 조직의 GitHub 저장소 연결
- 여러 저장소를 하나의 프로젝트 단위로 통합 관리

### 02. Pull Request 수집 및 AI 요약

- 연결된 저장소의 병합된 Pull Request 수집
- PR 제목, 본문, Commit, 변경 파일 및 변경 내용 분석
- AI를 활용한 PR별 작업 내용 요약
- PR 작성자 및 GitHub 원문 링크 제공

### 03. 기능명세서 분석 및 구조화

- 기능명세서 PDF 업로드 및 분석
- AI를 활용한 기능과 세부 요구사항 추출
- 추출된 기능의 수정, 병합, 분리 및 삭제
- 사용자 검토를 통한 기능 목록 보정

### 04. 기능명세서와 PR 대조

- 기능 및 세부 요구사항과 관련된 PR 분석
- 여러 저장소에 걸친 관련 PR 통합 조회
- 기능과 PR의 연결 근거 제공
- 사용자 검토를 통한 관련 PR 추가 및 삭제

<br>

## 🔄 서비스 이용 흐름

```mermaid
flowchart TD
    A[GitHub 로그인 및 프로젝트 생성] --> B[GitHub 저장소 연결]
    B --> C[Pull Request 수집 및 AI 요약]
    B --> D[기능명세서 PDF 업로드]
    D --> E[기능 및 세부 요구사항 추출]
    E --> F[사용자 검토 및 수정]
    C --> G[기능명세서와 PR 대조]
    F --> G
    G --> H[기능별 관련 PR 및 연결 근거 확인]
    H --> I[사용자 검토 및 결과 보정]
```

기능명세서가 없는 경우에도 GitHub 저장소를 연결하여 PR별 작업 내용을 확인할 수 있습니다.

<br>

## 🎬 서비스 시연

<div align="center">

<img src="./assets/banner.png" width="100%" alt="갈피 서비스 소개" />

[갈피 서비스 시연 영상 바로가기](https://www.youtube.com/watch?v=s62BR1dwsz4)


## 🔍 핵심 기술 및 설계

### 1. 기능명세서와 개발 기록의 구조화

프로젝트마다 기능명세서의 작성 형식이 다르고, GitHub PR 역시 작성자마다 기록 방식과 정보의 상세 수준이 다릅니다.

갈피는 기능명세서를 기능과 세부 요구사항 단위로 구조화하고, PR의 제목, 본문, Commit 및 변경 내용을 분석하여 작업 내용을 정리합니다.

이를 통해 서로 다른 형태의 개발 산출물을 기능 단위로 대조할 수 있도록 구성했습니다.

### 2. 근거 기반 기능-PR 매칭

단순히 관련 PR을 나열하는 것이 아니라, 기능의 세부 요구사항과 실제 PR 작업 내용 사이의 관련성을 분석하고 연결 근거를 제공합니다.

하나의 기능에 대해 프론트엔드와 백엔드 등 여러 저장소의 관련 PR을 함께 확인할 수 있습니다.

관련 PR의 존재만으로 기능의 구현 완료 여부를 판단하지 않으며, 사용자가 제공된 근거를 바탕으로 직접 판단할 수 있도록 설계했습니다.

### 3. 사용자 검토 기반 AI 분석

AI의 분석 결과를 확정된 결과로 취급하지 않습니다.

사용자가 추출된 기능명세를 직접 수정하거나, 잘못 연결된 PR을 제외하고 필요한 PR을 추가할 수 있도록 구성했습니다.

이를 통해 AI 분석의 한계를 보완하고 사용자가 최종 분석 결과를 직접 관리할 수 있도록 설계했습니다.

### 4. 비동기 AI 작업 및 상태 관리

시간이 오래 소요되는 PR 분석, 기능명세서 추출 및 기능 대조 작업을 비동기로 처리합니다.

프론트엔드에서는 작업 상태를 주기적으로 조회하여 분석 진행 상태, 완료, 실패 및 재시도 상태를 사용자에게 제공합니다.

AI 응답에 대한 형식 검증, 분석 결과 저장, 실패 처리 및 재시도 로직을 구성하여 안정적인 분석 흐름을 지원합니다.

<br>

## 🛠 기술 스택

### Frontend

![React](https://img.shields.io/badge/React-61DAFB?style=flat-square&logo=react&logoColor=black)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-646CFF?style=flat-square&logo=vite&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white)
![TanStack Query](https://img.shields.io/badge/TanStack_Query-FF4154?style=flat-square&logo=reactquery&logoColor=white)
![React Router](https://img.shields.io/badge/React_Router-CA4245?style=flat-square&logo=reactrouter&logoColor=white)

### Backend

![Java](https://img.shields.io/badge/Java_21-007396?style=flat-square&logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring_Boot-6DB33F?style=flat-square&logo=springboot&logoColor=white)
![Spring Security](https://img.shields.io/badge/Spring_Security-6DB33F?style=flat-square&logo=springsecurity&logoColor=white)
![Spring Data JPA](https://img.shields.io/badge/Spring_Data_JPA-6DB33F?style=flat-square&logo=spring&logoColor=white)
![Gradle](https://img.shields.io/badge/Gradle-02303A?style=flat-square&logo=gradle&logoColor=white)
![Flyway](https://img.shields.io/badge/Flyway-CC0200?style=flat-square&logo=flyway&logoColor=white)
![Apache PDFBox](https://img.shields.io/badge/Apache_PDFBox-D22128?style=flat-square&logo=apache&logoColor=white)

### Database & Cache

![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?style=flat-square&logo=redis&logoColor=white)

### AI & External API

![OpenAI](https://img.shields.io/badge/OpenAI_API-412991?style=flat-square&logo=openai&logoColor=white)
![GitHub API](https://img.shields.io/badge/GitHub_API-181717?style=flat-square&logo=github&logoColor=white)
![GitHub App](https://img.shields.io/badge/GitHub_App-181717?style=flat-square&logo=github&logoColor=white)
![GitHub OAuth](https://img.shields.io/badge/GitHub_OAuth-181717?style=flat-square&logo=github&logoColor=white)

### Infrastructure & CI/CD

![AWS EC2](https://img.shields.io/badge/AWS_EC2-FF9900?style=flat-square&logo=amazonec2&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![Docker Compose](https://img.shields.io/badge/Docker_Compose-2496ED?style=flat-square&logo=docker&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)
![Nginx](https://img.shields.io/badge/Nginx-009639?style=flat-square&logo=nginx&logoColor=white)
![Vercel](https://img.shields.io/badge/Vercel-000000?style=flat-square&logo=vercel&logoColor=white)
![Let's Encrypt](https://img.shields.io/badge/Let's_Encrypt-003A70?style=flat-square&logo=letsencrypt&logoColor=white)

<br>

## 🏆 프로젝트 성과

- 성공회대학교 제17회 IT 경진대회 출품 및 전시
- **성공회대학교 제17회 IT 경진대회 은상 수상**

<br>

## 📅 개발 기간

**2026.07.20 ~ 2026.10.07**

| 구분 | 기간 | 주요 내용 |
| :--- | :--- | :--- |
| 기획 | 2026.07.20 ~ 2026.07.28 | 문제 정의, 서비스 기획, 주요 기능 및 사용자 흐름 설계 |
| 개발 | 2026.07.29 ~ 2026.10.07 | 프론트엔드 및 백엔드 개발, 외부 API 연동, 통합 테스트 및 배포 |

<br>

## 📂 Repositories

| Repository | Description |
| :--- | :--- |
| [Galpiii/frontend](https://github.com/Galpiii/frontend) | React, TypeScript 기반 웹 클라이언트 |
| [Galpiii/backend](https://github.com/Galpiii/backend) | Spring Boot 기반 REST API 및 AI 분석 서버 |

<br>

## 👥 Team Members

<div align="center">

| 박연지 | 이우빈 |
| :---: | :---: |
| <img src="https://github.com/yeonja23.png" width="130px" /> | <img src="https://github.com/0xwb7.png" width="130px" /> |
| Backend | Frontend / Backend |
| [@yeonja03](https://github.com/yeonja03) | [@0xwb7](https://github.com/0xwb7) |

</div>

### 박연지 | Backend

- 서비스 기획 및 UI/UX 공동 설계
- 기능명세서 PDF 분석 및 기능 구조화 기능 개발
- 기능명세서와 Pull Request 분석 결과 대조 및 매칭 기능 개발
- Docker 환경 구성 및 AWS EC2 자동 배포 환경 구축

### 이우빈 | Frontend / Backend

- 서비스 기획 및 UI/UX 공동 설계
- 프론트엔드 전체 기능 및 화면 개발
- 프론트엔드 배포 환경 구축
- GitHub OAuth 로그인 및 사용자 인증 기능 개발
- GitHub Pull Request 수집 및 AI 분석 기능 개발

<br>

---

<div align="center">

**흩어진 개발 작업에서, 프로젝트의 갈피를 잡으세요.**

</div>
