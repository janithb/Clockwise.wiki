# Frequently Ask Questions:

###1. Why do we really need an another Java scheduler?
   When we are developing a [Audit4j](http://audit4j.org), we had requirements to schedule jobs and it should have cron like scheduling. We have thought about [Quartz](http://quartz-scheduler.org/)and it is not lightweight enough to integrate with audit4j framework. Then we looking for the Cron4j then it causes the licensing issues.

###2. Is it really re-inventing the wheel?
   We tough to develop the audit4j without re-inventing the the wheel and without any licensing violations. After several surveys, [Spring Scheduling](http://docs.spring.io/spring/docs/current/spring-framework-reference/html/scheduling.html) implementations are adopted as a base.

###3. When do I use Clockwise?
   If you are using Spring, we encourage to use Spring scheduling. If you want lightweight scheduling library, Clockwise will fit for you.

