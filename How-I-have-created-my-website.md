# How I have created my production website in four days

I bought this domain ([https://perit.hu](https://perit.hu)) about 10 years ago, and there has been a lot here. Initially I did a small blog with the synology NAS wordpress engine, it worked for about 5 years, but then slowly I saw that the content was getting not-pc, so I shut it down. For years there was nothing, but I had long thought that as a software developer, it would be appropriate for me to create a website.

I had an experiment a few months ago, when I loaded a Kubernetes cluster on a machine at home and started running a site on it as a test. But I found that it was hacked within about 1 hour, so I had to restore the machine from backup. So that didn't work.

Anyway, during this time, I have gained a lot of experience in running home infrastructure. I have seen, for example, that all public sites are under constant attack. Their primary target is the mail server, which they hacked once, and they put about 100.000 spam in the mail queue, which my little server started to process, but then I noticed and closed that loophole.

But now I have decided the following:
- I need only a simple infrastructure, nothing overcomplicated
- Secured with a real certificate, which allows https
- Angular should be the frontend, probably no backend will be needed

I worked on the project for a total of 4 days, 2 of which were spent on building the infrastructure and 2 days on the Angular project. The infra is a simple linux, with all ports closed except 80 and 443. The site runs on an nginx server in docker. The deployment is done with docker-compose, it takes about 20 seconds to put a new version in production.

I got the certificate from [Let's Encrypt](https://letsencrypt.org) free of charge.

The most puzzling part was the design of the site. I wanted a simple site, no complicated menu structure, no fancy colors. You can simply scroll from top to bottom, and the marketing goal is at the very end.

Of course, my goal was to make the site responsive so that it would display properly on all devices. I looked at the websites of a few well-known companies to get some ideas, and finally the OTP Bank website was the model.

So simply there's a header, there's the body where the content is placed in plain content boxes, and there's a footer with my phone number an email address.

I used bootstrap-grid to scale the boxes, this is the best.

The only minimal headache was formatting the content. I wanted the content to be markdown-like. I looked through a bunch of these libs, but found that they were all pretty heavy-weight, complicated, and difficult to use. So I did it myself instead, it wasn't that complicated.

Of course, I did not implement all the markdown formatting rules, only plain text and unsorted list, that was enough.

For example, the source of the introduction box looks like this:
```
Me, and my friends making high quality software as professionals, since more than 30 years.

- Senior *full stack developer* and *solution architect* with a strong backend focus.
- Skilled in *Java*, *Spring*, *Spring Cloud*, *Microservice* architecture, *Angular*, *OpenShift*, *Kubernetes*, RabbitMQ, Apache *Kafka*, Camunda, Docker, *Redis*, TypeScript, SQL, Qt, XML, SOAP, REST, OOP, UML, design patterns, SonarQube, JUnit, *Mockito*, C#/.Net, PowerShell, C/C++, SVN, Git, ClearCase, JIRA, Confluence, *Gradle*, *Maven*, Jenkins, *Keycloak*, and more.
- Experienced in designing, implementing, and testing large, scalable, and *highly available* software systems.
- Proficient in understanding customer needs, advising on software solutions, creating work breakdown structures, coordinating project teams, and writing high-quality documentation.
- Languages: *German* - full professional fluency, *English* - professional working proficiency, *Hungarian* - mother tongue.
```

For the bold formatting, I made a pipe that uses a regex to recognize the `*text*` pattern and substitutes it with `<strong>text</strong>`. I scan the file, process it line by line, and if a line starts with a '-', then I replace this with `<ul><li>line</li></ul>`. That's pretty much it. And the result looks like this:

![](picture.png)

Check it yourself: [https://perit.hu](https://perit.hu)