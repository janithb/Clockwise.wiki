# Frequently Ask Questions:

###1. Why do we really need an another Java scheduler?
   When we were developing a [Audit4j](http://audit4j.org), we had requirements to schedule jobs and it should contains Cron featuring scheduling. We thought about [Quartz](http://quartz-scheduler.org/) and it is not lightweight enough to integrate with audit4j framework. Then we went for the Cron4j then it causes the licensing issues. The biggest issue we had is, we wanted a managed thread provider ([JSR-236 API](https://jcp.org/ja/jsr/detail?id=236)) coupled with application container.

###2. Is it really re-inventing the wheel?
   We tough to develop the audit4j without re-inventing the the wheel and without any licensing violations. After several surveys, [Spring Scheduling](http://docs.spring.io/spring/docs/current/spring-framework-reference/html/scheduling.html) implementations are adopted as a base.

###3. When do I use Clockwise?
   If you are using Spring, we encourage to use Spring scheduling. If you want lightweight scheduling library, Clockwise will perfectly fit for you.

