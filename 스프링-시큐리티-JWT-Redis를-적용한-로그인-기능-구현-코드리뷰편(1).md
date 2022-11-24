# 스프링 시큐리티 JWT Redis를 적용한 로그인 기능 구현 코드리뷰편(1)

## 시큐리티 구조

<img width="260" alt="image" src="https://user-images.githubusercontent.com/61505572/198681631-c923e78a-4d5a-4d1b-94a9-31b1341d343f.png">

JWT 설정
- TokenProvider : 사용자 정보로 JWT 토큰을 생성 혹은 조회
- JwtFilter : Custom Filter

Spring Security 설정
- JwtSecurityConfig : JwtFilter 추가
- JwtAccessDeniedHandler : 403 에러
- JwtAuthenticationEntryPoint : 401 에러
- SecurityConfig : 시큐리티에 필요한 설정
- SecurityUtil : SecurityContext 에서 전역으로 사용자 정보를 제공하는 유틸 클래스

... 추후 업데이트 예정