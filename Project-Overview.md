# Project Overview

## 📌 프로젝트 소개
- 온라인 서점 애플리케이션 구현(밀리의 서재)
- 사용자 인증 및 권한 기반 도서 관리 시스템 구축
- 개인 라이브러리, 리뷰, 검색 히스토리 등 사용자의 독서 활동을 기록하고 관리
- 확장 가능한 도메인 구조 설계 및 모듈화된 서비스 개발

## ✨ 주요 기능
- 회원가입 / 로그인 (Srping Security + JWT 기반 인증)
- book, library, review, searchHistory CRUD
- 캐싱을 이용한 검색기능

## 🛠 기술 스택
| 영역 | 기술 |
|------|------|
| 언어 / 프레임워크 | Java 17, Spring Boot 3.x |
| 빌드 툴 | Gradle |
| ORM | Spring Data JPA, QueryDSL |
| 보안 | Spring Security, JWT 인증 |
| DB | MySQL |
| 테스트 | JUnit5, Spring Security Test, Mockito |
| API 통신 | RESTful API, ApiResponse 표준 응답 구조 |
| 예외 처리 | 글로벌 예외 핸들러, 도메인별 ErrorC

## 🏗 시스템 구조 요약
- 자세한 구조는 [[Architecture]] 페이지 참고
