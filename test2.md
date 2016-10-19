What is the difference between @Component, @Controller and @RestController annotations? 
@Controller is used to mark classes as Spring MVC Controller.
@RestController is a convenience annotation that does nothing more than adding the @Controller and @ResponseBody annotations
Spring 4.0 introduced @RestController, a specialized version of the controller which is a convenience annotation that does nothing more than add the @Controller and @ResponseBody annotations. By annotating the controller class with @RestController annotation, you no longer need to add @ResponseBody to all the request mapping methods. The @ResponseBody annotation is active by default
10.	How to make control move from web.xml to DispatcherServlet? *

For a Java servlet to be accessible from a browser, we must tell the servlet container what servlets to deploy, and what URL's to map the servlets to. This is done in the web.xml file of your Java web application. It informs the Web/Servlet container where to look for the servlet, its respective servlet-mapping, filters and any needed additional one-time configurations.

In a Spring based application, we are concerned with primarily the DispatcherServlet, that dispatches requests to the handlers, which further redirects the request to the appropriate controller method based on the handler mappings.
SUBMIT
1. Setup a Task Repository

In order to track GitHub issues within Eclipse you need to setup one or more issue (task) repositories. Mylyn provides a Task Repository view which you can use to add new task repositories. The pattern for a GitHub issue repository is simply the URL to the GitHub repository http://github.com/<username>/<reponame>.

2. Setup Queries

Once your task repository is configured you can create Queries to determine which tasks to display. You can structure your queries to show tasks pertaining to specific milestones, labels, or who is assigned to the task. In this example, I’ve created a query to show all the bugs that are marked Milestone 1.0.0.

Tasks can now be viewed in the Task List view. You can quickly search for tasks and filter (and sort them) by different criteria. Progress can also be tracked as work items are completed.


Select a task to see the milestone, description and even comment directly on the issue. You can even modify attributes such as label, milestone and bug status (open or closed).

3. Focusing on the Task-At-Hand

While bringing your tasks into the IDE is a good first step, to keep you focused on your work, Mylyn offers a ‘task focused’ way of working. There is lots of information about the Task Focused UI and benefits of this workflow. The key is to activate a particular task before working. One major advantage to this method of working is that Mylyn will automatically generate commit comments for you based on the task.

The commit comment template can be configured under Mylyn -> Team. If you use #${task.key} in your template (or simply #task_number in your commit message), GitHub will automatically update the issue with a link to the commit (once you’ve pushed your changes back to GitHub of course).

For example, I used #1 in my commit message which results in the issue having a link to the particular commit (7de0447…). This is a tremendous help for traceability between issues and source code.

In addition to #<issue_number>, several other annotations can be used in a Git commit. For example, if you say fixes #<issue_number> in a commit message, the issue will be automatically closed when the commit is pushed back to GitHub. Other synonyms include:
fixes #xxx
fixed #xxx
fix #xxx
closes #xxx
close #xxx
closed #xxx
For more information on working with GitHub issues, check out https://github.com/blog/831-issues-2-0-the-next-generation.
4. Managing Pull Requests

GitHub Pull requests provide a way to inform others of changes you’ve made to a GitHub repository. In many open source projects a master repository emerges (likely the one the binaries are eventually built from). Contributors can fork this repository and adapt it as they see fit. Once the fork has been modified, it’s often desirable to merge these changes back into the master repository. Pull requests provide a way for a contributor to indicate to a project maintainers that they have a set of changes ready for review.
Pull requests can also be used between different branches in a single repository.
To track pull requests, simply add another Task Repository (GitHub Pull Requests).

Whenever someone initiates a pull request it will show up in your task list. The Pull request can be viewed, merged, or even debated right from the Eclipse IDE. Once the pull request has been integrated (or rejected), the task can be closed. Notifications will be sent to all those watching the request. 

5. Working with Gists

Gists are simple ways of sharing small snippets of code with others. For example, say you have a snippet that shows a problem with a simple SWT program and you want to share it with others (to get feedback), you simply right-click the file in Eclipse and choose GitHub -> Create Gist. Gists are managed through task repositories as well, and you can configure a Query to show all your Gists.


You can view and comment on a Gist right from Eclipse. You can even clone a Gist to a local Git repository, update the file(s) and push the changes back to GitHub. Changes will then be reflected in your Gist editor.

6. Sharing your Configurations

GitHub makes it very easy to share repositories both publicly and privately, however using it within Eclipse still requires a number of setup steps (install the plugins, configure & clone the repositories, setup the Mylyn queries, etc…). Yoxos is a free service which automates this process for you, allowing you to get up and running faster. You simply define a profile that describes the tools you want to install, and the workspace settings (such as Git repository locations, Mylyn queries, checkstyle rules, etc…). Members of your team can launch this profile, completely automating the installation process (including dependency calculation).

For information on how you can use Yoxos with Git, please see my post on Sharing Git Configurations with your Team.
7. Summary

The Eclipse Community has moved away from CVS and in late 2012 the Eclipse Foundation will turn off CVS access. The Eclipse platform has already migrated to Git (along with over 60% of the Eclipse projects). As more and more Eclipse committers use the Git tooling, these plugins will continue to improve. GitHub has also been a big supporter of Eclipse, first providing Git mirrors of all the Eclipse projects and now helping with first class Git tooling for Eclipse. Check out http://eclipse.github.com/ for more information about Git and Eclipse.