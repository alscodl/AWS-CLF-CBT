# CloudPrep — AWS CLF-C02 CBT
<img width="930" height="892" alt="image" src="https://github.com/user-attachments/assets/94a2006f-8f59-4e45-9811-9a8729daf7ee" />
<img width="623" height="732" alt="image" src="https://github.com/user-attachments/assets/ececd827-1e1b-4e88-a114-be1c67c93583" />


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

## 문제은행 구성
현재 총 **126문항**을 수록했습니다.
- `src/questions.js`: 기존 기본 문항 26개와 문제은행 통합
- `src/questions-extra.js`: 추가 학습 문항 100개
- 각 문항은 고유 ID, 시험 영역, 문제 유형, 선택지, 정답, 해설, 입문자용 개념 설명으로 구성됩니다.
- 문제 데이터와 화면 코드는 분리되어 있어 문항만 추가하면 문제풀이, 영역별 통계, 오답 노트에 반영됩니다.

## 문제 추가 방법
`src/questions-extra.js`의 `rows` 배열에 문항을 추가합니다. 형식은 다음과 같습니다.

```js
['TSX35', 3, '질문 내용', ['선택지 A', '선택지 B', '선택지 C', '선택지 D'], [1], '정답인 이유와 오답 구분']
```
- 영역 번호는 1~4입니다.
- 정답은 선택지의 0부터 시작하는 인덱스 배열입니다. 복수 응답은 예: `[0, 2]`.
- ID는 중복되지 않도록 지정하세요. 기존 문항 ID는 변경하지 마세요. 브라우저 풀이 이력이 ID를 기준으로 연결됩니다.

## 시험 범위 및 주의사항
| 영역 | 공식 출제 비중 |
|---|---:|
| 클라우드 개념 | 24% |
| 보안 및 규정 준수 | 30% |
| 클라우드 기술 및 서비스 | 34% |
| 결제, 요금 및 지원 | 12% |

현재 126문항은 학습용으로 확장 중인 문제은행이며, 공식 시험의 모든 출제 범위를 완전히 포괄한다고 보장하지 않습니다. 모의 풀이 문항 수는 현재 등록된 문제 수에 따라 결정됩니다. 실제 시험 정보와 최신 출제 범위는 [AWS 공식 CLF-C02 시험 안내서](https://docs.aws.amazon.com/ko_kr/aws-certification/latest/cloud-practitioner-02/cloud-practitioner-02.html)를 확인하세요.

## 기술 스택
React 18 · Vite · Lucide React · Pretendard · shadcn/ui에서 영감을 받은 커스텀 컴포넌트 스타일
