# ReactApp1

[![English](https://img.shields.io/badge/Language-English-blue)](#english) 
[![Korean](https://img.shields.io/badge/Language-Korean-red)](#korean)

---

<a name="english"></a>
## 🇺🇸 English

Full-stack web application integrated with an ASP.NET Core 8.0 backend and a React (Vite) frontend.

### 🚀 Key Features

- **Backend**: ASP.NET Core 8.0 Web API (C#)
- **Frontend**: React 19 + Vite (TypeScript/JSX)
- **API Documentation**: Integrated Swagger UI
- **Package Manager**: Yarn
- **HTTPS**: Secure connection using .NET development certificates
- **Proxy Config**: Seamless API communication via Vite proxy

### 🛠 Getting Started

#### Prerequisites

- [.NET 8.0 SDK](https://dotnet.microsoft.com/download/dotnet/8.0)
- [Node.js](https://nodejs.org/) (LTS recommended)
- [Yarn](https://yarnpkg.com/getting-started/install)
- [Visual Studio 2022](https://visualstudio.microsoft.com/)

#### How to Run (Visual Studio)

1. Open `ReactApp1.sln` in Visual Studio.
2. Set `ReactApp1.Server` as the **Startup Project**.
3. Press **F5** to start debugging.
   - The backend server (Port: 7018) starts, and the **Swagger** page opens.
   - The frontend server (Port: 5173) starts automatically, and the **React App** page opens.

#### Manual Run (CLI)

**Frontend**
```bash
cd reactapp1.client
yarn install
yarn dev
```

**Backend**
```bash
cd ReactApp1.Server
dotnet run
```

### 📂 Project Structure

- `ReactApp1.Server/`: ASP.NET Core API project
- `reactapp1.client/`: Vite-based React project
- `.gitignore`: Optimized for Visual Studio and Node.js environments

---

<a name="korean"></a>
## 🇰🇷 한글 (Korean)

ASP.NET Core 8.0 백엔드와 React(Vite) 프론트엔드가 통합된 풀스택 웹 애플리케이션입니다.

### 🚀 주요 기능 및 특징

- **백엔드**: ASP.NET Core 8.0 Web API (C#)
- **프론트엔드**: React 19 + Vite (TypeScript/JSX)
- **API 문서화**: Swagger UI 통합
- **패키지 매니저**: Yarn
- **HTTPS**: .NET 개발 인증서를 활용한 보안 연결
- **프록시 설정**: Vite 프록시를 통한 원활한 API 통신

### 🛠 시작하기

#### 사전 준비 사항

- [.NET 8.0 SDK](https://dotnet.microsoft.com/download/dotnet/8.0)
- [Node.js](https://nodejs.org/) (LTS 권장)
- [Yarn](https://yarnpkg.com/getting-started/install)
- [Visual Studio 2022](https://visualstudio.microsoft.com/)

#### 실행 방법 (Visual Studio)

1. `ReactApp1.sln` 파일을 비주얼 스튜디오에서 엽니다.
2. `ReactApp1.Server` 프로젝트를 **시작 프로젝트**로 설정합니다.
3. **F5** 키를 눌러 디버깅을 시작합니다.
   - 백엔드 서버(Port: 7018)가 실행되며 **Swagger** 페이지가 열립니다.
   - 프론트엔드 서버(Port: 5173)가 자동으로 실행되며 **React 앱** 페이지가 열립니다.

#### 수동 실행 (CLI)

**프론트엔드**
```bash
cd reactapp1.client
yarn install
yarn dev
```

**백엔드**
```bash
cd ReactApp1.Server
dotnet run
```

### 📂 프로젝트 구조

- `ReactApp1.Server/`: ASP.NET Core API 프로젝트
- `reactapp1.client/`: Vite 기반 React 프로젝트
- `.gitignore`: 비주얼 스튜디오 및 Node.js 개발 환경에 최적화된 제외 설정
