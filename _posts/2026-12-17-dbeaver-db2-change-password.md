---
title: "DBeaver에 Db2 비밀번호 변경 메뉴를 넣었다: 이미 있던 코드를 한 줄로 연결한 첫 머지"
date: 2026-12-17 22:00:00 +0900
categories: [오픈소스]
tags: [dbeaver, db2, java, open-source, jcc]
description: "DBeaver의 Db2 LUW 연결에 '비밀번호 변경' 메뉴가 없던 이슈 #39163을, 만료 비밀번호 처리에 이미 쓰이던 JCC 드라이버 호출을 재사용해 해결하고 머지된 과정."
---

DBeaver에서 PostgreSQL이나 Oracle 연결을 우클릭하면 "Change password" 메뉴가 있다. 그런데 Db2 LUW 연결에는 이 메뉴가 없었다. Db2 사용자는 비밀번호를 바꾸려면 IBM 도구를 따로 열어야 했다.

이 문제는 [dbeaver/dbeaver#39163](https://github.com/dbeaver/dbeaver/issues/39163) 이슈로 올라와 있었고, 내가 보낸 PR [#43482](https://github.com/dbeaver/dbeaver/pull/43482)가 12월 16일에 머지됐다. 추가한 코드는 사실상 세 줄이다.

## 이미 기능은 있었다

이슈를 읽어 보니 메인테이너가 "기반은 이미 있다"고 적어 두었다. 실제로 `DB2DataSource`에는 `changeUserPassword()`라는 메서드가 있었다. 비밀번호가 만료된 상태로 접속할 때 새 비밀번호를 받는 용도로 추가된 것이고(#37988), 안에서는 JCC 드라이버의 `DB2Driver.changeDB2Password(url, user, oldPassword, newPassword)`를 부른다.

즉 비밀번호를 바꾸는 로직은 있었고, 빠진 건 **메뉴에서 그 로직으로 가는 연결**뿐이었다.

## DBeaver가 메뉴를 띄우는 방식

DBeaver는 각 데이터소스에 `getAdapter(Class)`로 "이 기능 지원하니?"를 묻는다. `DBAUserPasswordManager`를 돌려주는 데이터소스에만 "Change password" 메뉴가 붙는다. PostgreSQL, Oracle, SQL Server, HANA 같은 드라이버는 이미 이걸 구현하고 있었다.

그래서 할 일은 하나였다. Db2의 `getAdapter()`가 `DBAUserPasswordManager`를 요청받으면, 기존 `changeUserPassword()`를 감싼 구현을 돌려주는 것이다.

```java
} else if (adapter == DBAUserPasswordManager.class && !isBigSQL() && !isWarehouse()) {
    // Same JCC driver call as the expired password change in openConnection()
    return adapter.cast((DBAUserPasswordManager) this::changeUserPassword);
}
```

`DBAUserPasswordManager`가 메서드 하나짜리 인터페이스라 메서드 참조로 바로 넘길 수 있었다. Big SQL과 Warehouse 연결은 만료 비밀번호 경로에서도 빠져 있어서 똑같이 제외했다. 새 비밀번호 로직을 만들지 않았으니 검증해야 할 범위도 그만큼 작다.

## 진행 순서

1. **이슈에 먼저 댓글:** DBeaver 기여 가이드는 작업 전에 이슈에 먼저 알리라고 한다. 위 방향을 짧게 적고 "이렇게 해도 될까요?"라고 물었다.
2. **커밋 규칙 맞추기:** 커밋 메시지는 `dbeaver/dbeaver#39163` 접두어로 시작하고, AI 도움을 받았다면 `Assisted by: Claude`를 적는 게 이 저장소의 규칙이다. DCO나 CLA는 요구하지 않는다.
3. **PR 본문:** Before / After / How / Testing으로 나눠서 썼다. 테스트 항목에는 전체 제품 빌드와 실제 Db2 LUW 서버 테스트는 못 했고 CI에 맡겼다고 그대로 적었다.
4. **머지:** 정적 분석 봇은 이슈 0건, 팀원이 리뷰 후 머지했다.

## 배운 점

- **큰 프로젝트일수록 "이미 있는 코드"부터 찾는다.** 이번 PR의 핵심은 새 코드가 아니라 기존 메서드를 찾아 연결한 것이었다. 이슈의 메인테이너 코멘트가 그 힌트였다.
- **못 한 테스트는 숨기지 않는다.** 로컬에 Db2와 전체 빌드 환경이 없다는 걸 PR에 밝혔고, 변경 범위가 작고 이미 쓰이는 코드를 재사용한다는 점을 근거로 들었다. 리뷰어 입장에서 판단하기가 오히려 쉬워진다.
- **저장소마다 규칙이 다르다.** 같은 주에 머지된 다른 PR들은 DCO 서명이 필수였는데, DBeaver는 접두어와 AI 사용 표기를 요구했다. 기여 가이드를 먼저 읽는 게 시간을 아낀다.

이번 주에 python-ibmdb와 Ansible PostgreSQL 컬렉션 PR까지 세 개가 머지됐다. 평소 쓰는 도구에서 불편했던 걸 고쳐서 올리는 방식이 생각보다 잘 맞는다.
