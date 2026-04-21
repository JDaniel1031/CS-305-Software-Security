# CS-305 Software Security Portfolio

## Artifact: Artemis Financial Vulnerability Assessment Report

### Client Summary

The client, Artemis Financial, is a consulting company that provides individualized financial plans, including savings, retirement, investments, and insurance. Because of this, they handle sensitive financial and personal data. The main issue they wanted to address was improving the security of their RESTful API and protecting their application from external threats and vulnerabilities.

### Vulnerability Assessment Reflection

I think I did well identifying security vulnerabilities through both manual review and research. I was able to recognize issues like hardcoded credentials, lack of input validation, and outdated dependencies. Coding securely is important because it protects sensitive data, prevents attacks like SQL injection or XSS, and helps maintain trust with users. For a financial company, security is critical because a breach could lead to fraud and loss of customer confidence.

### Challenges and Learning

One of the more challenging parts was the static testing portion. The dependency-check tool did not run properly due to the NVD API changes, so I had to manually research vulnerabilities using CVE databases. Even though it was frustrating, it actually helped me understand how vulnerabilities are tracked and documented in the real world.

### Security Improvements

I increased layers of security by identifying fixes such as:

- Moving credentials out of source code
- Implementing input validation
- Enabling HTTPS
- Adding authentication and authorization
- Upgrading outdated dependencies

In the future, I would use tools like OWASP Dependency-Check, Snyk, and static code analysis tools to assess vulnerabilities and decide on mitigation strategies.

### Ensuring Secure and Functional Code

To make sure the application stayed functional and secure, I focused on best practices like parameterized queries, proper error handling, and secure configurations. After refactoring, I would test the application again and rerun security scans to make sure no new vulnerabilities were introduced.

### Tools and Resources Used

Some tools and practices I used that will help me in the future include:

- OWASP guidelines and Top 10
- Maven dependency-check plugin
- CVE and NVD databases
- Secure coding practices in Java
- Input validation and parameterized queries

### What I Would Show Employers

From this assignment, I would show employers my ability to:

- Perform a vulnerability assessment
- Identify real-world security issues in code
- Research and understand CVEs
- Create a mitigation plan to improve application security

This project demonstrates both technical skills and an understanding of secure software development practices.
