# HabitApp – Java CI/CD with Jenkins, SonarQube, Docker, ECR, Helm & Argo CD on AWS EKS

## 1. Overview
Production-style CI/CD for a Spring Boot (Java 21) application.
**Jenkins** handles Continuous Integration; **Argo CD** handles Continuous Deployment (GitOps).
Jenkins never runs kubectl – it only pushes an image and commits the new tag to Git.

## 2. Architecture

    GitHub (HabitApp) --> Jenkins (EC2)
                            |- Maven build & unit tests
                            |- SonarQube analysis + Quality Gate
                            |- Docker multi-stage build
                            |- Push image --> Amazon ECR (habitapp:<build>-<git-sha>)
                            |- Update image.tag --> GitHub (habitapp-gitops)
                                                      |
                              Argo CD (EKS) <---------+  watches repo, auto-sync
                                    |
                              Amazon EKS (Helm release, 3 replicas)
                                    |
                              NGINX Ingress --> AWS Load Balancer --> Users

## 3. Links
| Item | Value |
|---|---|
| Application repo | https://github.com/moni15sha/HabitApp |
| GitOps repo | https://github.com/moni15sha/habitapp-gitops |
| Container registry | __ACCOUNT__.dkr.ecr.ap-south-1.amazonaws.com/habitapp |
| Application URL | __APPURL__ |
| Health endpoint | __APPURL__/actuator/health |

## 4. Tech Stack
| Layer | Tool |
|---|---|
| Language / Build | Java 21, Spring Boot 3, Maven |
| CI | Jenkins Declarative Pipeline on EC2 (Ubuntu) |
| Code quality | SonarQube with Quality Gate |
| Container | Docker multi-stage, eclipse-temurin:21-jre-alpine, non-root |
| Registry | Amazon ECR (immutable tags, scan on push) |
| Packaging | Helm 3 |
| CD / GitOps | Argo CD (auto-sync, self-heal, prune) |
| Platform | Amazon EKS (2 x t3.medium), NGINX Ingress, metrics-server |

## 5. Repository Contents
**HabitApp**
- src/, pom.xml – Spring Boot app, unit tests, Actuator health probes
- Dockerfile – multi-stage build, minimal JRE image, runs as UID 1000
- .dockerignore – excludes target, .git, IDE files
- Jenkinsfile – CI pipeline

**habitapp-gitops**
- helm/habitapp/ – Chart.yaml, values.yaml, templates (Deployment, Service, ConfigMap, Ingress, ServiceAccount)
- argocd/application.yaml – Argo CD Application

## 6. Jenkins Pipeline Stages
| # | Stage | Purpose |
|---|---|---|
| 1 | Checkout | Pull source from GitHub |
| 2 | Maven Build | mvn clean compile |
| 3 | Unit Test | mvn test, JUnit report |
| 4 | SonarQube Analysis | Static code analysis |
| 5 | Quality Gate | Abort pipeline if gate fails |
| 6 | Image Versioning | Tag = BUILD_NUMBER-shortGitSHA |
| 7 | Docker Build | Multi-stage image build |
| 8 | Push Image to ECR | Auth via EC2 IAM role (no stored AWS keys) |
| 9 | Update Helm Configuration | New tag written to gitops values.yaml |
| 10 | Commit Deployment Change | Commit + push; Argo CD deploys |

## 7. Kubernetes Configuration
- Replicas: 3
- Strategy: RollingUpdate, maxSurge 1, maxUnavailable 0 (zero downtime)
- Readiness probe: /actuator/health/readiness
- Liveness probe: /actuator/health/liveness
- Resources: requests 100m CPU / 256Mi, limits 500m CPU / 512Mi
- Config: ConfigMap (env vars) + Secret habitapp-secret (created outside Git)
- Exposure: ClusterIP Service -> NGINX Ingress -> AWS ELB

## 8. Security
- Jenkins credentials (github-creds, sonar-token) stored in Jenkins Credentials, used via withCredentials – never in code.
- ECR access via IAM instance role jenkins-ec2-role (least privilege: AmazonEC2ContainerRegistryPowerUser). Jenkins has no EKS access.
- Kubernetes Secret created with kubectl, never committed.
- Container runs as non-root (UID 1000), readOnlyRootFilesystem, no privilege escalation, all capabilities dropped.
- Dedicated ServiceAccount, automountServiceAccountToken: false, no RBAC role.
- ECR immutable tags and vulnerability scan on push.

## 9. Deployment & Rollback
Deploy: push code -> Jenkins builds -> new tag committed to gitops repo -> Argo CD auto-syncs -> rolling update.

Rollback (GitOps):

    cd habitapp-gitops
    git revert HEAD --no-edit
    git push origin main

Tested: deploying a non-existent tag (broken-v999) created one failing pod while the 3 existing pods kept serving HTTP 200; git revert restored the healthy version.

## 10. Monitoring & Troubleshooting

    kubectl -n habitapp get pods -o wide
    kubectl -n habitapp top pods
    kubectl -n habitapp logs -l app=habitapp --tail=50 --prefix
    kubectl -n habitapp describe pod <pod>
    kubectl -n habitapp get events --sort-by=.lastTimestamp
    kubectl -n argocd get application habitapp

## 11. Setup Summary
1. EC2 Ubuntu t3.large with IAM role; install Java, Maven, Docker, Jenkins, AWS CLI; SonarQube in Docker.
2. Configure Jenkins plugins, credentials and SonarQube server; SonarQube token and webhook.
3. Create ECR repository habitapp.
4. eksctl create cluster; install metrics-server and ingress-nginx; create namespace and secret.
5. Install Argo CD; apply argocd/application.yaml.
6. Create Jenkins pipeline job from SCM and build.

## 12. Screenshots
See the screenshots/ folder: Jenkins stages, SonarQube Quality Gate, ECR tags, GitOps commit, Argo CD Synced/Healthy, pods, rolling update, rollback, monitoring, security.
