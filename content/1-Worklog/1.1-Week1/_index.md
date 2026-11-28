---
title: "Week 1 Worklog"
date: 2026-09-14
weight: 1
chapter: false
pre: " <b> 1.1. </b> "
---

<style>
table {
  width: 100%;
  table-layout: fixed;
}
th:nth-child(1), td:nth-child(1) { width: 7%; }
th:nth-child(2), td:nth-child(2) { width: 53%; }
th:nth-child(3), td:nth-child(3) { width: 12%; }
th:nth-child(4), td:nth-child(4) { width: 12%; }
th:nth-child(5), td:nth-child(5) { width: 16%; word-break: break-all; }
</style>

### Week 1 Objectives:

- Get familiar with the internship environment at First Cloud AI Journey (FCAJ) and grasp the basic learning roadmap.
- Successfully initialize a personal AWS account and take advantage of study support credit packages.
- Set up initial basic security layers for the account (IAM), configure cost alerts (AWS Budgets), and enable activity logging (CloudTrail) to avoid unexpected charges.
- Install and configure the AWS CLI command-line tool on a personal computer to serve future hands-on labs.
- Gain an overview of AWS technical support packages (AWS Support Plans).

### Tasks to be carried out this week:

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| Mon | - **Initialize AWS Account:** <br>&emsp; + Register and activate a new AWS account. <br>&emsp; + Complete all 5 initial onboarding tasks to receive the $100 AWS Credits package for hands-on practice. | 14/09/2026 | 14/09/2026 | <https://aws.amazon.com/> |
| Tue | - **Identity and Access Management (IAM):** <br>&emsp; + Understand the differences between the Root account and an IAM User. <br>&emsp; + Create a dedicated IAM User account for daily tasks instead of using the Root user. <br>&emsp; + Grant appropriate access permissions (Permissions/Policies) to the newly created IAM User. | 15/09/2026 | 15/09/2026 | <https://000002.awsstudygroup.com/> |
| Wed | - **Cost Management and Account Monitoring:** <br>&emsp; + Learn about and set up AWS Budgets to track and receive daily cost alerts. <br>&emsp; + Enable basic AWS CloudTrail to log management activities and API call history on the account. | 16/09/2026 | 16/09/2026 | <https://000007.awsstudygroup.com/> <br> <https://docs.aws.amazon.com/awscloudtrail/latest/userguide/cloudtrail-user-guide.html> |
| Thu | - **Install and Configure AWS CLI:** <br>&emsp; + Learn how to interact with AWS services via the command-line interface. <br>&emsp; + Download and install AWS CLI on a personal computer and configure authentication credentials (Access Key, Secret Key, Region) using the created IAM account. | 17/09/2026 | 17/09/2026 | <https://docs.aws.amazon.com/streams/latest/dev/setup-awscli.html> |
| Fri | - **Learn about AWS Support:** <br>&emsp; + Research AWS support plans (Basic, Developer, Business, Enterprise). <br>&emsp; + Understand the process of submitting a support request (Support Ticket) and troubleshooting channels during system operations. | 18/09/2026 | 18/09/2026 | <https://000009.awsstudygroup.com/1-support-plans/> |

### Week 1 Achievements:

- **Completed secure account setup:** Successfully created an AWS account, received the full $100 practice credits, and grasped the core security principle of not using the Root account for daily operations. Instead, created and used a separate IAM User with clearly defined permissions.
- **Proactively controlled budget and monitored the system:** Learned how to set up cost alert thresholds via AWS Budgets to prevent the risk of unexpected charges during the learning process. Also understood the role of AWS CloudTrail in tracking account activity history.
- **Mastered basic working tools:** Successfully installed AWS CLI on a personal computer and connected to the AWS account using the IAM User's authentication keys, laying the groundwork for quickly managing resources via the command line in subsequent weeks.
- **Clearly understood AWS support mechanisms:** Grasped the differences in benefits, response times, and costs among AWS Support plans, and learned how to create technical or billing support requests when encountering issues while using the services.