# Welcome to the Andalos wiki!

# 패키지 구조
```text
com.taeyoon.api
├── domain                # 엔터티와 비즈니스 규칙을 포함하는 최내부 계층
│   ├── model             # 도메인 모델(엔터티, 값 객체 등)
│   └── service           # 도메인 서비스
│
├── application           # 애플리케이션의 비즈니스 로직을 구현하는 사용 사례 계층
│   ├── dto               # 데이터 전송 객체
│   ├── service           # 응용 서비스 (비즈니스 로직의 구현)
│   └── exception         # 응용 계층의 예외 정의
│
├── infra                 # 인프라스트럭처 계층 (데이터베이스, 메시징 시스템 등 외부와의 통신을 담당)
│   ├── persistence       # 데이터베이스 접근과 관련된 구현 (리포지토리 구현체)
│   ├── configuration     # 애플리케이션 설정과 관련된 클래스
│   └── external          # 외부 시스템과의 통신을 담당
│
└── interfaces            # 인터페이스 어댑터 계층 (사용자 인터페이스, 웹 API 등)
    ├── web               # 웹 인터페이스 (컨트롤러)
    ├── cli               # 커맨드라인 인터페이스
    └── rest              # REST API 인터페이스
```

오늘은 여기까지...