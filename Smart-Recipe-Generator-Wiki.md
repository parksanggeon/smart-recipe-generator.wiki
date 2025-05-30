## 개요
Smart Recipe Generator는 AI와 클라우드 기술을 활용하여 사용자가 입력한 재료를 기반으로 맞춤형 레시피를 생성하고, 이미지 및 음성까지 생성하는 통합 서비스입니다.

레시피 데이터베이스를 활용하여 다양한 레시피를 추천

OpenAI API를 통해 레시피 및 이미지, 음성 생성

클라우드 저장소(S3 등)와 연계한 이미지 업로드 및 저장


##  기술 스택
Frontend: React (Next.js), Tailwind CSS

Backend: Node.js (Express), Next.js API Routes

Database: MongoDB (Mongoose)

AI Integration: OpenAI GPT, DALL·E, TTS (Text-to-Speech)

Authentication: NextAuth.js

Cloud: AWS S3 (또는 Cloudinary)

CI/CD & Hosting: Vercel


##  주요 기능

✅ 맞춤형 레시피 생성

사용자 입력 재료 기반 레시피 추천 (OpenAI GPT)

재료별 태그 분류 및 최적 레시피 선택


✅ 레시피 이미지 생성

DALL·E 기반의 레시피 이미지 생성

사용자가 이미지 업로드 가능


✅ 음성 안내 생성

레시피 단계별 음성 안내 (TTS)

오디오 파일 재생 및 다운로드 지원


✅ 사용자 기능

로그인/회원가입 (NextAuth)

레시피 좋아요 및 소유 레시피 관리

개인화된 레시피 추천



프로젝트 실행

# 의존성 설치
npm install


# 개발 서버 실행
npm run dev


##  개발자 가이드

레시피 데이터 처리: /types 폴더 내 ExtendedRecipe, RecipeDocument 타입 정의

API 호출 유틸리티: utils/api.ts 내 call_api, getServerSidePropsUtility 등

AI 연동: OpenAI API 키를 .env.local에 추가하고, API 호출은 백엔드 라우트(/api/)에서 관리

이미지 처리: 이미지 업로드는 AWS S3 (또는 Cloudinary), 생성은 OpenAI DALL·E

🛠️ 유지보수 및 업데이트
📢 Unsplash API는 현재 미사용 (이미지 처리는 OpenAI 및 직접 업로드로 대체)

🔄 AI 기능 추가 예정: 레시피 단계별 이미지 생성, 개인화 추천 강화

🐛 버그 수정 및 테스트 강화 중



