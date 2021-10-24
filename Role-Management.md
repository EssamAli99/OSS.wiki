I tried to use Microsoft Identity Framework to generate general flexible role management system where admin can create roles and assign permissions to these roles.
### The idea
1. All system pages (controllers) should be saved in AppPage table and functions that can be done on each page (controller actions) should be saved in AppPageAction table
2. I used the role claims to save each role permissions. 
3. In any page/function (controller/action) I check if current user/Role has right permission to access this controller/action
4. To make code more generic, I created a MVC filter attribute and use it in the base controller.
5. To make this more efficient, I get role permission into cache 

the next diagram describes the idea

  ![Permission Settings](https://github.com/EssamAli99/OSS/blob/master/OSS.Web/permission%20settings.png)