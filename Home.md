Welcome to the toktok wiki!

## 데이터베이스 스키마

_경고 : 아래 내용은 최신 내용을 반영하지 않을 수 있습니다. 실제 스키마는 소스를 확인해 주세요. https://github.com/parti-xyz/toktok/blob/master/db/schema.rb_

* User : 회원
https://github.com/plataformatec/devise devise gem이라는 라이브러리로 회원의 정보를 관리합니다. 아래 컬럼을 제외하고는 devise gem에서 자동으로 만들어진 컬럼입니다.

** nickname : 닉네임
** provider와 uid : 소셜로그인을 제공하는 업체와 그 업체에서 제공한 유일한 회원 구분자
** role : 역할
