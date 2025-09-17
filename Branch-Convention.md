## 전체 브랜치 구조
``` text
main
├─ dev
│  ├─ feat/do-something-1
│  └─ feat/do-something-2
├─ release/deploy_version-release_version
└─ hotfix/fix-something
```

## 브랜치 유형 및 역할
### main
- 실제 서비스 배포 및 프로덕트의 최종 안정 버전을 관리하는 브랜치
- 항상 배포 가능한 상태가 유지되어야 하며, QA와 코드 리뷰를 거친 코드만 Merge

### dev
- 개발 중인 기능들의 통합 작업이 이루어지는 브랜치
- 여러 feature 브랜치에서 개발된 코드를 병합하여, 기능 별 테스트와 통합 테스트를 수행

### feat/*
- 새로운 기능(Feature) 단위로 생성되는 작업 브랜치
- 네이밍은 `feat/feature_name`을 규칙으로 한다
- dev 브랜치에서 분기하며 개발 완료 후 dev로 merge하며, 병합 후 브랜치는 삭제하는 것을 원칙으로 한다

### release/*
- 배포 준비 및 최종 QA 단계에서 사용되는 브랜치
- 네이밍은 `release/main_version-release_version`을 규칙으로 한다
- dev 브랜치에서 분기하며 배포 전 버전 조정, 최종 버그 수정, 문서화 등을 거친다
- 준비가 완료되면 main에 merge한다

### hotfix/*
- 운영 중인 서비스에서 긴급하게 수정이 필요한 버그 발생 시 사용하는 브랜치
- main에서 직접 분기하여 버그를 수정한 후 main과 dev에 모두 merge한다