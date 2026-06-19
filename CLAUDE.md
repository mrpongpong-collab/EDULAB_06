# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## 프로젝트 개요

유명 명언을 한국어/영어로 보여주는 정적 단일 페이지 웹 애플리케이션. 빌드 도구나 외부 의존성 없이 순수 HTML/CSS/JS 하나의 파일(`index.html`)로 구성.

## 개발 방법

`index.html`을 브라우저에서 직접 열면 됨. 서버나 빌드 과정 불필요.

## 아키텍처

모든 코드가 `index.html` 안에 존재:
- **명언 데이터**: JS 배열 객체(`quotes`), 각 항목은 `ko`, `en`, `authorKo`, `authorEn`, `category` 필드로 구성
- **카테고리**: 삶(Life), 성공(Success), 사랑(Love), 지혜(Wisdom), 용기(Courage)
- **두 가지 보기 모드**: 카드 보기(단일 명언 + 네비게이션)와 목록 보기(전체 명언)
- **네비게이션**: 이전/다음/랜덤 버튼 + 키보드 방향키(←→) 및 스페이스바
