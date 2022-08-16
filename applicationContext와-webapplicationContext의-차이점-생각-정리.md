결국엔 webapplicationContext가 applicationcontext를 상속받기때문에 
기본 스프링 매커니즘에서 applicationContext가 스프링 컨테이너가 맞긴한데 web mvc에서는 
root webapplicationConext(application context) 랑 webapplicationContext(디스패쳐서블릿에 대해)가 있는 것 같다.
그래서 스프링 ioc컨테이너 공식문서에는 applicationContext 라고 표현하고  webMVC 공식문서에는 root web application context라고 하는 것처럼 맥락마다 구현체를 다르게 두는 것 같다.