# How to Migrate a Course

This guide will outline the process for migrating a course from legacy OLI into Torus. At a high level, the process consists of using this digest tool to convert the XML content into a JSON format that Torus can ingest and upload media assets to S3.

## Prerequisites
* NodeJS 16+, Yarn, Git
* SVN URL and read-access to the repository of the course you want to migrate
* 


## Procedure
1. Make sure you have all the necessary dependencies installed
```
> node -v
v16.13.2

> yarn -v
1.22.17

> git --version
git version 2.32.0
```

2. Checkout the SVN repository of the course you wish to migrate into Torus
```
svn co https://svn.oli.cmu.edu/svn/some/course/branch/v1_0_0 some_course_v1_0_0
```

3. Configure S3 access using .env
    1. 