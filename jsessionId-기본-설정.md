## jsessionId는 처음 세션이 생성되었을 때만 url 뒤에 붙는다(기본 설정)
### 세션 기본 설정
스프링 프레임 워크에서 Tomcat 서버는 HttpSession을 최초 호출시 URL에 jsessionId를 붙인다.

새 세션이 만들어질 때 클라이언트가 쿠키를 지원하는 여부를 서버가 알 수 없음으로 쿠키와 URL에 모두 jsessionId가 만들어 진다.

따라서 별다른 설정을 하지 않으면 두 번째 요청부터 세션을 쿠키에 담아 보내오면 URL에 jsessionId를 붙이지 않고, 쿠키에 세션이 없으면 계속 URL에 jsessionId를 붙이게 된다.
### URL에 jsessionId 붙이지 않기
application.properties에서 다음과 같이 설정하면 처음부터 URL에 jsessionId를 붙이지 않는다.
> server.servlet.session.tracking-modes=COOKIE


참고 : https://offbyone.tistory.com/339