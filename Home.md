# 뉴BI 스TOP Wiki

## Project Overview
- 프로젝트 목표:
- 핵심 기능:
- 사용 기술 스택:

<br>

## User Flow

<br>

## Git Flow (Branch Strategy)

뉴BI 스TOP 팀은 안정적인 협업을 위해 **Git Flow** 브랜치 전략을 사용합니다.  

### 📌 주요 브랜치
- **main**  
  - 실제 배포가 이루어지는 브랜치  
  - 항상 안정적인 코드만 유지  
- **develop**  
  - 모든 기능이 통합되는 브랜치  
  - feature 브랜치 개발이 끝나면 여기로 PR & Merge  

### 🌱 보조 브랜치
- **feature/**  
  - 새로운 기능 개발 시 사용  
  - 예: `feature/#이슈번호-로그인`, `feature/#이슈번호-메인뷰`  
- **release/**  
  - 배포 직전 QA 및 버그 수정 단계  
  - 예: `release/1.0.0`  
- **hotfix/**  
  - 운영 중 긴급 버그 수정 시 사용  
  - 예: `hotfix/1.0.1`  

### 🔖 Workflow 예시
1. `develop` 브랜치에서 `feature/#이슈번호-로그인` 생성  
2. 기능 개발 완료 → `develop`으로 Pull Request 후 코드 리뷰 & Merge  
3. 여러 기능이 모이면 `release/1.0.0` 브랜치 생성 → QA & 버그 수정  
4. 안정화되면 `main`에 Merge & Tag (`v1.0.0`)  
5. 동시에 `develop`에도 Merge하여 싱크 유지  
6. 긴급 이슈 발생 시 `hotfix/버전`에서 수정 후 `main`과 `develop`에 Merge  

### 📖 Commit & PR 규칙
- **Commit Message**: `[#이슈번호]feat: 새로운 기능 추가`
- **Pull Request**:  
  - 제목: `Feature/login 구현`  
  - 내용: 작업 내역 / 변경 사항 / 체크리스트  
  - 최소 1명 이상 리뷰 후 Merge  

<br>

## Documents
- [Team Blog](https://ada13team.tistory.com/)

<br>

## Teams
<table>
  <tr>
    <td align="center">
      <a href="https://github.com/yeoseongil">                 
        <img alt="yeoseongil" src="https://avatars.githubusercontent.com/yeoseongil" width="120" />            
      </a>
    </td>
    <td align="center">
      <a href="https://github.com/dbsghdz1">                 
        <img alt="dbsghdz1" src="https://avatars.githubusercontent.com/dbsghdz1" width="120" />            
      </a>
    </td>
    <td align="center">
      <a href="https://github.com/SeungEEE">                 
        <img alt="SeungEEE" src="https://avatars.githubusercontent.com/SeungEEE" width="120" />            
      </a>
    </td>
    <td align="center">
      <a href="">                 
        <img alt="" src="https://avatars.githubusercontent.com/u/0?v=4" width="120" />            
      </a>
    </td>
    <td align="center">
      <a href="https://github.com/">                 
        <img alt="" src="https://avatars.githubusercontent.com/u/0?v=4" width="120" />            
      </a>
    </td>
    <td align="center">
      <a href="https://github.com/">                 
        <img alt="" src="https://avatars.githubusercontent.com/u/0?v=4" width="120" />            
      </a>
    </td>
  </tr>
  <tr>
    <td align="center"><b>iOS Dev</b></td>
    <td align="center"><b>iOS Dev</b></td>
    <td align="center"><b>iOS Dev</b></td>
    <td align="center"><b>Design</b></td>
    <td align="center"><b>Design</b></td>
    <td align="center"><b>PM</b></td>
  </tr>
  <tr>
    <td align="center">
      <a href="https://github.com/yeoseongil"><b>iL</b></a>
    </td>
    <td align="center">
      <a href="https://github.com/dbsghdz1"><b>Hong</b></a>
    </td>
    <td align="center">
      <a href="https://github.com/SeungEEE"><b>Ian</b></a>
    </td>
    <td align="center">
      <a href=""><b>Jina</b></a>
    </td>
    <td align="center">
      <a href=""><b>Juni</b></a>
    </td>
    <td align="center">
      <a href=""><b>Zigu</b></a>
    </td>
  </tr>
</table>