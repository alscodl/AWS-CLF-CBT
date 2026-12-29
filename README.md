# CloudPrep — AWS CLF-C02 CBT

AWS Certified Cloud Practitioner(CLF-C02) 시험을 준비하기 위한 한국어 학습형 CBT입니다. React + Vite SPA로 구현했으며 풀이 기록은 브라우저 localStorage에 저장됩니다.

## 주요 기능
- 영역별 문제 풀이 및 연습 세션, 단일 선택 / 복수 응답
- 정답 확인 후 상세 해설과 입문자용 인프라 개념 설명
- 브라우저별 풀이 기록, 정답률, 오답 노트 및 재도전
- 영역별 핵심 개념 학습
- GitHub Actions를 통한 GitHub Pages 자동 빌드 및 배포

## 로컬 실행
```bash
npm install
npm run dev
```

## GitHub Pages 배포
1. 저장소 **Settings → Pages → Build and deployment → Source**에서 **GitHub Actions**를 선택합니다.
2. `main` 브랜치에 push하거나 Actions에서 **Deploy AWS CLF CBT to GitHub Pages**를 실행합니다.
3. 배포 주소: https://alscodl.github.io/AWS-CLF-CBT/

## 문제 추가 방법
문제 데이터는 `src/questions.js`의 `questions` 배열에서 관리합니다. 화면 코드와 분리되어 있어 문항만 추가하면 문제풀이, 영역별 통계, 개념 학습, 오답 노트에 자동 반영됩니다.

```js
{
  id: 'TS10',                 // 고유 ID
  domain: 3,                  // 1~4
  type: 'single',             // 'single' 또는 'multiple'
  question: '질문 내용',
  options: ['선택지 A', '선택지 B', '선택지 C', '선택지 D'],
  answer: [1],                // 정답 선택지의 0부터 시작하는 인덱스
  explanation: '정답인 이유와 오답 구분',
  concept: '처음 배우는 사람을 위한 배경 개념'
}
```
- 복수 응답은 `type: 'multiple'`, `answer: [0, 2]`처럼 정답 인덱스를 배열로 지정합니다.
- 기존 문항 ID는 변경하지 마세요. 브라우저 풀이 이력이 ID를 기준으로 연결됩니다.
- ID는 중복되지 않도록 지정하세요.

## 시험 범위 및 주의사항
| 영역 | 공식 출제 비중 |
|---|---:|
| 클라우드 개념 | 24% |
| 보안 및 규정 준수 | 30% |
| 클라우드 기술 및 서비스 | 34% |
| 결제, 요금 및 지원 | 12% |

현재 문제은행은 개념 학습을 위한 초기 연습 문항입니다. 공식 시험의 65문항 전체를 재현하거나 모든 출제 범위를 포괄하는 완성형 문제은행은 아닙니다. 모의 풀이 문항 수는 현재 등록된 문제 수에 따라 결정됩니다. 실제 시험 정보와 최신 출제 범위는 [AWS 공식 CLF-C02 시험 안내서](https://docs.aws.amazon.com/ko_kr/aws-certification/latest/cloud-practitioner-02/cloud-practitioner-02.html)를 확인하세요.

## 기술 스택
React 18 · Vite · Lucide React · Pretendard · shadcn/ui에서 영감을 받은 커스텀 컴포넌트 스타일
