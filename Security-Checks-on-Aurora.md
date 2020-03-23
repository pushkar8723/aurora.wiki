On this page, I am documenting down various checks that have been put in place on Aurora. Hoping that in future it may help others figure out loopholes in the system.

### XSS Protection

For this, we automatically add headers in each response using [.htaccess](https://github.com/pushkar8723/aurora/blob/master/Web%20Interface/.htaccess) file
> ![XSS Protection](https://user-images.githubusercontent.com/2996493/77225679-39ab9000-6b97-11ea-80b8-cfc63c326275.png)

### SQL Injection

We also escape all `$_POST` and `$_GET` variables in each request. Aurora doesn't use other http methods.
> ![sql injection](https://user-images.githubusercontent.com/2996493/77225704-8b541a80-6b97-11ea-9f74-61b3569b4d34.png)

### Cookie policies and CSRF

We don't do an explicit CSRF check but use cookie policies to safeguard the user. We set cookie's `samesite` param to `Lax`, ensuring cross-site requests will not have session information. Thus, mitigating the risk of CSRF. We also mark our cookies as HTTP only. Thus, making them inaccessible in JavaScript Document.cookie to prevent XSS attacks.

> ![csrf protection](https://user-images.githubusercontent.com/2996493/77230413-fd3d5b80-6bb9-11ea-9f75-45a077be15fd.png)

### Docker Secrets Protection

Since we started using docker secrets to store MySQL credentials and also the fact that users can run any code on our system. We needed to protect these credentials. Otherwise, the user can execute a program to get all env variables to get this information. For this, before executing any user's program, we modify the permission for the files in `/run/secrets` location to be readable only by the root user.

> ![docker secrets protection](https://user-images.githubusercontent.com/2996493/77225786-775ce880-6b98-11ea-8ea8-3b3e984b5c8d.png)

### Fork bombs and other sanity checks

We run all user submitted code by an unprivileged account. This helps in protecting certain sensitive files like the ones where all correct answers are stored. We also limit the max number of processes this user can spawn to 100. This protects against fork bombs.

Finally, we run the program for a limited period after that we kill all processes that might have been spawned by this user to stop any long-running program.

> ![fork bomb](https://user-images.githubusercontent.com/2996493/77225993-88a6f480-6b9a-11ea-9ad6-5e905f10f354.png)

If you feel that I missed out on certain necessary checks, please [raise an issue](https://github.com/pushkar8723/aurora/issues/new). I will solve it on priority.
