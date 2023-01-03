# What are the best practices in the context of git.
* It can be a set of steps that can allow one to use the tool efficiently.
* The branching and source tree of a project can be tricky if the best practices are not followed.
# Why do we need to know about the best practices of git.
* It is easy to manage our code and streamline development.
* Comes very important when you're working in a team.
# What would happen if anyone doesn't follow this?
* If someone doesn't follow the best practices or good practices of git can lead to hectic situations when working with multiple people.
* One person's work can affect another person's work.
## So, Now we are pretty much sure why we should know and use the best practices of git.
# Different Best Practices.
##  Make incremental, Small changes.
> > Implement the feature in small parts and commit the changes and it will be easy to manage the merge.
##  Keep commits atomic.
> > Keep the commits small in one part and another one is that the commit should be atomic i.e. one commit should have similar types of changes like backend implementation, Frontend implementation, Data changes and etc. 
##  Develop using branches.
> > Branching is a good concept when you are working in a team. The team can manage multiple branches which will speed up the development process.
##  Write descriptive commit messages.
> > The Code can explain its story but for that, you must know its back story and for that good summarised form of your code changes can make too much difference which can be written as a commit message.
##  Code reviews.
> > The evaluation of everything is important and when it comes to the code it is code review you can have thoughts of other and corner cases which someone others 
##  Identify a branching strategy.
> > * Centralized workflow: Teams use only a single repository and commit directly to the main branch.
> > * Feature branching: Teams use a new branch for each feature and don’t commit directly to the main branch.
> > * GitFlow: An extreme version of feature branching in which development occurs on the develop branch, moves to a release branch, and merges into the main branch.
> > * Personal branching: Similar to feature branching, but rather than develop on a branch per feature, it’s per developer. Every user merges with the main branch when they complete their work.
##  Avoid rewriting the master’s history.
> > Your commits must contain your changes and nothing else even an indentation of other lines of code. It decreases the purpose of authorship of commits.
##  Keep the branched updated from the production or main branch.
> > When you are working on separate your branch must be the latest from the master or release branch as it can minimize the count of conflicts.
##  Know the tool.
> > To understand and use the tool you must know its capabilities. It makes the developer's life very easy to manage the repository. 
# 10 Most Commonly Used git Commands.
1. git init.
2. git clone.
3. git branch.
4. git checkout.
5. git add.
6. git commit.
7. git push.
8. git pull.
9. git merge
10. git status.
# Opinions of people who working since long time.
* Must not set password permanently so you can check what you are committing.
* Always work on the latest source code.
* If you are shadow then you must check configs
* You should review the files that are modified in your commit.
* 



