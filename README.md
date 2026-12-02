# Lab 1: CI/CD Pipelines Analysis

## 1. The "Why": Business Value of CI/CD

I think the biggest business benefit of implementing a CI/CD pipeline is being able to deliver quality software consistently while minimizing human error. Having developers manually perform the same tasks every time an application needs to be deployed is not an efficient use of their time. It also introduces unnecessary risk. Something as simple as forgetting to execute a command could result in downtime, which could ultimately cost the company money. By automating these processes, developers can dedicate more time to improving the product while the business benefits from faster, more reliable releases.

## 2. The "How": Continuous Integration vs. Continuous Deployment

Continuous Integration (CI) is the process of frequently merging code changes into a shared repository and automatically running builds and tests to ensure those changes do not break existing functionality. Continuous Deployment (CD) takes it a step further by automatically deploying those changes to production once they have passed all required checks.

Essentially, CI is responsible for validating the code, while CD is responsible for releasing it. The transition occurs once the code has been successfully integrated and validated. It is also important to distinguish Continuous Deployment from Continuous Delivery. Continuous Delivery still allows for manual approval before releasing changes to production, whereas Continuous Deployment automates that final step as well.

## 3. Tool Comparison: GitHub Actions

I would recommend GitHub Actions for a small startup that is already using GitHub. From both a financial and operational standpoint, it makes sense to leverage the platform the team is already using rather than introduce another tool that requires additional configuration and maintenance.

According to the article, GitHub Actions offers native integration with GitHub repositories, making it relatively easy to configure automated workflows. The article also highlights its free-tier allowance of 2,000 Linux runner minutes per month and its marketplace of reusable actions. For a startup with limited financial resources and a small development team, these features would allow the team to implement CI/CD without unnecessarily increasing expenses or adding complexity to its development process.

## 4. Flexibility vs. Simplicity

A scenario in which I could see Jenkins being more beneficial is within a large financial institution that maintains its own infrastructure, relies on legacy systems, and has strict security and compliance requirements.

An organization like this may need to perform customized security scans, integrate with proprietary internal systems, and deploy applications across multiple environments. Jenkins' extensive plugin ecosystem and ability to be self-hosted would give the organization greater control over how and where these processes are executed.

While Jenkins requires more configuration and ongoing maintenance, I think the additional overhead would be justified in an environment where security, customization, and control take priority over simplicity.

## 5. Personal Connection

In my recent Full-Stack Deployment lab, I deployed a MERN application using Render and MongoDB Atlas. While Render handled the deployment automatically, I still had to manually test each CRUD operation to ensure that the frontend, backend, and database were communicating properly. This included creating a task, refreshing the application to verify that the data persisted, updating the task, and deleting it.

I could improve this process by implementing a CI/CD pipeline using GitHub Actions. Automated integration tests could be executed against a separate test database whenever changes are pushed to the repository. If any of the tests fail, the pipeline could prevent those changes from being deployed.

Rather than having to manually verify the same functionality after every deployment, I could automate those checks and identify potential issues before they reach production.

## References

- [GitHub Actions vs. GitLab CI vs. Jenkins: Which CI/CD Tool Fits Your Stack?](https://dev.to/alex_aslam/github-actions-vs-gitlab-ci-vs-jenkins-which-cicd-tool-fits-your-stack-21d6)
- [DevOps CI/CD Explained in 100 Seconds](https://www.youtube.com/watch?v=scEDHsr3APg)
- [CI/CD Tutorial using GitHub Actions](https://www.youtube.com/watch?v=YLtlz88zrLg)