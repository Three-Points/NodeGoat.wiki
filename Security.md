> This section will be to explain the vulnerabilities regarding good web security practices.

## Introduction

As developers, we must be as safe as possible when developing a software product.

Sometimes, we need to adjust our standards to try to intend complete and cover all vulnerabilities. Understand that nothing it will maintain covered.

> Before all, we need a tool that requirements scanner ex. [nodejs scanner](https://github.com/ajinabraham/nodejsscan) or [Synk](https://snyk.io/).

In order of analysis, I've documented the vulnerabilities of this project with Snyk.

After of initialize account and add the project to inspect, We have a little dashboard with a resume of our vulnerabilidades.

> **Note.**
> This documentation is reported as reference with [OWASP Node Goat Tutorial](https://nodegoat.herokuapp.com/tutorial).

## A1 - 1 Server Side JS Injection

**Description**

> _Web Application use JavaScript to manage events. In specific, the developers are used to handled each events with a function `handledOperation` when use `eval` function to detect and parse incoming data as parameter of that function._

**Background**

This vulnerability can be very critical and damaging by allowing attacker to send various types of commands. So, the function doesn't parse the information and the backend take that request and then it will trigger the respective event.

For example, we have the next example:

![DoS_initial](https://github.com/Three-Points/zentrity/blob/development/project/assets/DoS_initial.png)

Then, enter any input the kill of process `process.kill(process.pid)`.

![DoS_end](https://github.com/Three-Points/zentrity/blob/development/project/assets/DoS_end.png)

Finally, the system doesn't works.

![DoS_result](https://github.com/Three-Points/zentrity/blob/development/project/assets/DoS_result.png)

**Way to prevent**

To prevent this vulnerability, its necessary to validate user input both frontend and server side.

Also, the `eval` function though is needed to get tag values in html but we can use an state such as redux or other alternatives.

## A8 - Cross-Site Request Forgery (CSRF)

**Description**

> _When is developed an application client-server, to have of protection with only JWT, it's to pretend that the token authorization expires and thats all. Of fact, reduce the possibility to be insecure session control. Add a layer to recognition as origin of each request is the key of all client-server application._

**Background**

To use a browser for creating communication between services  with HTTP protocol, we can send to another server our credentials by authorization.

For example, we have the next example:

![CSRF_initial](https://github.com/Three-Points/zentrity/blob/development/project/assets/CSRF_initial.png)

Then, assuming that we interact with other web pages with our active session.

![CSRF_link](https://github.com/Three-Points/zentrity/blob/development/project/assets/CSRF_link.png)

Finally, we redirect our information to another web site and then, other people could login and use our authorization session.

![CSRF_final](https://github.com/Three-Points/zentrity/blob/development/project/assets/CSRF_final.png)

> **Note.**
> For this activity, I used the mirror to this project `https://github.com/ckarande/nodegoat-csrf-attack`.

**Way to prevent**

The recommendation article, is use the express `csrf` middleware to provides an effective secure knowledge which hide the fields form or header fields.

Also, we can use a `cors` library to prevent this issue and describe a white list for wrapping our application clients (web or mobiles).


