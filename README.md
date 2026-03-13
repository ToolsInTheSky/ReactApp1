# ReactApp1

ASP.NET Core 8.0 백엔드와 React(Vite) 프론트엔드가 통합된 풀스택 웹 애플리케이션입니다.

## 🚀 주요 기능 및 특징

- **Backend**: ASP.NET Core 8.0 Web API (C#)
- **Frontend**: React 19 + Vite (TypeScript/JSX)
- **API Documentation**: Swagger UI 통합
- **Package Manager**: Yarn
- **HTTPS**: .NET 개발 인증서를 활용한 보안 연결
- **Proxy Config**: Vite 프록시를 통한 원활한 API 통신

## 🛠 시작하기

### 사전 준비 사항

- [.NET 8.0 SDK](https://dotnet.microsoft.com/download/dotnet/8.0)
- [Node.js](https://nodejs.org/) (LTS 권장)
- [Yarn](https://yarnpkg.com/getting-started/install)
- [Visual Studio 2022](https://visualstudio.microsoft.com/)

### 실행 방법 (Visual Studio)

1. `ReactApp1.sln` 파일을 비주얼 스튜디오에서 엽니다.
2. `ReactApp1.Server` 프로젝트를 **시작 프로젝트**로 설정합니다.
3. **F5** 키를 눌러 디버깅을 시작합니다.
   - 백엔드 서버(Port: 7018)가 실행되며 **Swagger** 페이지가 열립니다.
   - 프론트엔드 서버(Port: 5173)가 자동으로 실행되며 **React 앱** 페이지가 열립니다.

### 수동 실행 (CLI)

#### 프론트엔드
```bash
cd reactapp1.client
yarn install
yarn dev
```

#### 백엔드
```bash
cd ReactApp1.Server
dotnet run
```

## 📂 프로젝트 구조

- `ReactApp1.Server/`: ASP.NET Core API 프로젝트
- `reactapp1.client/`: Vite 기반 React 프로젝트
- `.gitignore`: 비주얼 스튜디오 및 Node.js 개발 환경에 최적화된 제외 설정

## ⚙️ 주요 설정 사항

- **포트 번호**: 
  - 백엔드: `https://localhost:7018`
  - 프론트엔드: `https://localhost:5173`
- **오프라인 미러링**: `.yarnrc` 설정을 통해 패키지 오프라인 설치를 지원합니다.
