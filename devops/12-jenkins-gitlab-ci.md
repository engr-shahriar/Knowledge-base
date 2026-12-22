# Module 12: Jenkins ও GitLab CI/CD

[⬅ পূর্ববর্তী: GitHub Actions](11-cicd-github-actions.md) | [Course home](README.md) | [পরবর্তী: Cloud ও AWS Fundamentals ➡](13-cloud-aws-fundamentals.md)

**Level:** Intermediate · **সময়:** ৩ ঘণ্টা · **Hands-on:** হ্যাঁ

---

## 12.1 কেন আরও দুটো CI tool?

চাকরির বাজারে আপনি তিনটি জগৎ দেখবেন:

- **GitHub Actions**: নতুন project, startup, open source (আগের module)
- **Jenkins**: ব্যাংক, টেলিকম, বড় enterprise। ১৫+ বছরের পুরনো pipeline, হাজারো plugin। অনেক job posting-এ এখনো Jenkins চাওয়া হয়।
- **GitLab CI/CD**: যারা GitLab ব্যবহার করে (প্রায়ই self-hosted, নিরাপত্তা-সচেতন প্রতিষ্ঠান)

ধারণা একই (stage, job, step, artifact, secret), শুধু লেখার ভঙ্গি আলাদা। একটা ভালো করে জানলে বাকিগুলো এক সপ্তাহে শেখা যায়।

| ধারণা | GitHub Actions | GitLab CI | Jenkins |
|---|---|---|---|
| Config file | `.github/workflows/*.yml` | `.gitlab-ci.yml` | `Jenkinsfile` |
| ভাষা | YAML | YAML | Groovy DSL |
| ধাপের দল | job | job (stage-এ ভাগ) | stage |
| Machine | runner | runner | agent/node |
| Secret | secrets | CI/CD variables (masked) | Credentials |
| Hosting | GitHub-এর SaaS | SaaS বা self-hosted | সবসময় নিজে চালাতে হয় |

---

## 12.2 Jenkins: Docker দিয়ে চালু করা

```bash
docker network create jenkins
docker volume create jenkins_home

docker run -d --name jenkins --network jenkins \
  -p 8080:8080 -p 50000:50000 \
  -v jenkins_home:/var/jenkins_home \
  --restart unless-stopped \
  jenkins/jenkins:lts-jdk21
```

| Port | কাজ |
|---|---|
| 8080 | Web UI |
| 50000 | Agent (worker machine) সংযোগ |

প্রথম admin password:

```bash
docker exec jenkins cat /var/jenkins_home/secrets/initialAdminPassword
```

Browser-এ `http://localhost:8080` → password দিন → **Install suggested plugins** → admin user বানান।

### Jenkins-এর স্থাপত্য

```
          ┌──────────────────┐
          │  Jenkins Controller│  ◀ UI, scheduling, config (এখানে build চালাবেন না)
          └────────┬─────────┘
       ┌───────────┼────────────┐
       ▼           ▼            ▼
   Agent 1      Agent 2     Docker/K8s agent   ◀ আসল build এখানে
  (Linux)      (Windows)    (প্রতিটি build-এ নতুন)
```

💡 Production-এ controller-এ build চালাবেন না (executor 0 করে দিন)। আধুনিক পদ্ধতি: প্রতিটি build-এর জন্য Kubernetes-এ নতুন pod agent (Kubernetes plugin)।

---

## 12.3 প্রথম Pipeline (Declarative Jenkinsfile)

Repo-র root-এ `Jenkinsfile`:

```groovy
pipeline {
    agent any                               // যেকোনো available agent-এ চালাও

    environment {
        IMAGE = "myorg/shop-api"
        TAG   = "${env.GIT_COMMIT.take(7)}"  // commit SHA-এর প্রথম ৭ অক্ষর
    }

    options {
        timeout(time: 30, unit: 'MINUTES')  // ৩০ মিনিটের বেশি চললে বাতিল
        buildDiscarder(logRotator(numToKeepStr: '20'))   // শুধু শেষ ২০টা build রাখো
    }

    stages {
        stage('Checkout') {
            steps { checkout scm }          // যে repo থেকে Jenkinsfile এসেছে সেটা আনো
        }

        stage('Test') {
            agent { docker { image 'python:3.12-slim' } }   // এই stage একটা container-এ
            steps {
                sh 'pip install -r requirements.txt pytest'
                sh 'pytest -v --junitxml=report.xml'
            }
            post {
                always { junit 'report.xml' }   // test ফলাফল UI-তে দেখাও
            }
        }

        stage('Build Image') {
            steps {
                sh 'docker build -t $IMAGE:$TAG .'
            }
        }

        stage('Push') {
            when { branch 'main' }          // শুধু main-এ
            steps {
                withCredentials([usernamePassword(
                    credentialsId: 'dockerhub',
                    usernameVariable: 'USER', passwordVariable: 'PASS')]) {
                    sh 'echo "$PASS" | docker login -u "$USER" --password-stdin'
                    sh 'docker push $IMAGE:$TAG'
                }
            }
        }

        stage('Deploy to Prod') {
            when { branch 'main' }
            steps {
                input message: 'Production-এ deploy করব?', ok: 'হ্যাঁ, deploy'   // মানুষের অনুমোদন
                sh './scripts/deploy.sh $TAG'
            }
        }
    }

    post {
        success { echo '✅ Pipeline সফল' }
        failure { echo '❌ Pipeline ব্যর্থ' }   // এখানে Slack/email notify plugin বসান
        always  { cleanWs() }                  // workspace পরিষ্কার
    }
}
```

| Block | কাজ |
|---|---|
| `pipeline { }` | পুরো pipeline |
| `agent` | কোথায় চলবে |
| `environment` | Variable |
| `stages / stage / steps` | ধাপের ক্রম |
| `sh '...'` | Shell command (Windows agent-এ `bat`) |
| `when` | শর্ত |
| `input` | মানুষের অনুমোদনের জন্য থামো |
| `withCredentials` | Secret সাময়িকভাবে variable-এ, log-এ `****` |
| `post` | শেষে কী করবে (success/failure/always) |

### Jenkins-এ job বানানো

1. **New Item** → নাম দিন → **Multibranch Pipeline** বাছুন (প্রতিটি branch ও PR-এর জন্য নিজে নিজে job বানায়)
2. Branch Sources → GitHub/Git → repo URL ও credential
3. Save। Jenkins repo scan করে `Jenkinsfile` খুঁজে build শুরু করবে।
4. **Webhook** দিন (GitHub repo → Settings → Webhooks → `http://<jenkins>/github-webhook/`), যাতে push হলেই build হয়।

### Credentials যোগ করা

Manage Jenkins → **Credentials** → System → Global → Add: ধরন (Username with password / Secret text / SSH key), ID (যেমন `dockerhub`)। Jenkinsfile-এ সেই ID ব্যবহার হয়।

### Shared Library: অনেক repo-তে একই pipeline

৫০টা microservice-এর প্রতিটিতে ১০০ লাইনের Jenkinsfile copy না করে, একটা **Shared Library** repo-তে logic রাখুন, আর প্রতিটি service-এ:

```groovy
@Library('company-pipeline') _
standardPythonPipeline(imageName: 'shop-api')
```

### Jenkins-এর বাস্তব সমস্যা (যেগুলো আপনাকে সামলাতে হবে)

- **Plugin hell:** Plugin update-এ অন্য plugin ভাঙে। Update আগে test instance-এ করুন, plugin তালিকা code হিসেবে রাখুন।
- **Configuration as Code (JCasC):** Jenkins-এর সব setting UI-তে click না করে YAML-এ (`jenkins.yaml`)।
- **Backup:** `jenkins_home` volume নিয়মিত backup।
- **Security:** Jenkins নিয়মিত update রাখুন, anonymous access বন্ধ, script approval সাবধানে।

---

## 12.4 GitLab CI/CD

GitLab-এ repo-র root-এ `.gitlab-ci.yml` রাখলেই pipeline চালু। GitLab.com-এ shared runner বিনামূল্যে (সীমিত মিনিট) পাওয়া যায়।

```yaml
stages:                       # stage-এর ক্রম; একই stage-এর job সমান্তরালে চলে
  - test
  - build
  - deploy

variables:
  IMAGE: $CI_REGISTRY_IMAGE:$CI_COMMIT_SHORT_SHA   # GitLab-এর নিজস্ব registry

default:
  image: python:3.12-slim     # সব job-এর default container

lint:
  stage: test
  script:
    - pip install ruff
    - ruff check .

unit-test:
  stage: test
  script:
    - pip install -r requirements.txt pytest
    - pytest -v --junitxml=report.xml
  artifacts:
    reports:
      junit: report.xml       # MR-এ test ফলাফল দেখাবে

build-image:
  stage: build
  image: docker:27
  services:
    - docker:27-dind          # Docker-in-Docker: job-এর ভেতরে docker চালাতে
  script:
    - echo "$CI_REGISTRY_PASSWORD" | docker login -u "$CI_REGISTRY_USER" --password-stdin $CI_REGISTRY
    - docker build -t $IMAGE .
    - docker push $IMAGE
  rules:
    - if: $CI_COMMIT_BRANCH == $CI_DEFAULT_BRANCH   # শুধু main-এ

deploy-staging:
  stage: deploy
  script:
    - ./scripts/deploy.sh staging $CI_COMMIT_SHORT_SHA
  environment:
    name: staging
    url: https://staging.example.com
  rules:
    - if: $CI_COMMIT_BRANCH == $CI_DEFAULT_BRANCH

deploy-prod:
  stage: deploy
  script:
    - ./scripts/deploy.sh production $CI_COMMIT_SHORT_SHA
  environment:
    name: production
  when: manual                # UI-তে ▶ button চাপলে তবেই
  rules:
    - if: $CI_COMMIT_BRANCH == $CI_DEFAULT_BRANCH
```

| Keyword | কাজ |
|---|---|
| `stages` | Stage-এর ক্রম |
| `script` | Command |
| `image` / `services` | Job কোন container-এ চলবে / সাথে কোন সহায়ক container |
| `rules` | কখন চলবে (পুরনো `only/except`-এর আধুনিক রূপ) |
| `artifacts` | ফলাফল file রাখা |
| `cache` | Dependency cache |
| `environment` | Deploy-এর ইতিহাস ও URL UI-তে |
| `when: manual` | হাতে চালানো |
| `needs` | Stage-এর ক্রম না মেনে নির্দিষ্ট job-এর পরেই চালানো (DAG) |

**Predefined variable** (GitLab নিজে দেয়): `$CI_COMMIT_SHA`, `$CI_COMMIT_BRANCH`, `$CI_REGISTRY_IMAGE`, `$CI_PIPELINE_ID`, `$CI_DEFAULT_BRANCH`।

**Secret:** Project → Settings → CI/CD → **Variables** → Masked ও Protected (শুধু protected branch-এ পাওয়া যাবে) চিহ্নিত করুন।

### নিজের runner

```bash
# একটা Linux server-এ
curl -L "https://packages.gitlab.com/install/repositories/runner/gitlab-runner/script.deb.sh" | sudo bash
sudo apt install gitlab-runner
sudo gitlab-runner register      # GitLab UI থেকে পাওয়া URL ও token দিন, executor: docker
```

### Template ও include

```yaml
include:
  - template: Jobs/SAST.gitlab-ci.yml          # GitLab-এর তৈরি security scan
  - project: myorg/ci-templates
    file: /python.yml                           # নিজেদের shared template
```

---

## 12.5 কোনটা কখন বেছে নেবেন? (Architect-এর দৃষ্টিতে)

| পরিস্থিতি | পরামর্শ |
|---|---|
| Code GitHub-এ, নতুন project | GitHub Actions |
| Code GitLab-এ বা পুরো DevOps platform এক জায়গায় চাই | GitLab CI |
| ইতিমধ্যে শত শত Jenkins job, জটিল on-prem integration | Jenkins (ধীরে ধীরে আধুনিক করুন: JCasC, K8s agent, shared library) |
| কঠোর নিয়ম: code ও build প্রতিষ্ঠানের নিজের network-এর বাইরে যাবে না | Self-hosted GitLab বা Jenkins, অথবা self-hosted runner |

💡 নিজের অভিজ্ঞতা: tool বদলানোর চেয়ে **pipeline-এর গুণমান** বেশি জরুরি। দ্রুত feedback, পুনরাবৃত্তিযোগ্য build, নিরাপদ secret, আর deploy-এর পর স্বয়ংক্রিয় যাচাই, এই চারটি যেকোনো tool-এ সম্ভব।

---

## ✅ Checkpoint: এখন আপনি পারবেন…

- [ ] তিনটি CI tool-এর ধারণাগুলো মিলিয়ে দেখাতে (job/stage/agent/runner)
- [ ] Docker দিয়ে Jenkins চালিয়ে Multibranch Pipeline বানাতে
- [ ] Declarative Jenkinsfile লিখতে: stage, when, input, credentials, post
- [ ] `.gitlab-ci.yml` লিখতে: stages, rules, artifacts, environment, manual deploy
- [ ] কোন পরিস্থিতিতে কোন tool বেছে নেবেন যুক্তি দিতে

## 🧪 Practice

1. Docker-এ Jenkins চালান, `shop-api` repo-র জন্য Multibranch Pipeline বানিয়ে Test stage চালান। (Docker agent-এর জন্য "Docker Pipeline" plugin লাগবে, আর Jenkins container-কে docker ব্যবহারের সুযোগ দিতে হবে, নাহলে Test stage-এ `agent any` দিয়ে শুরু করুন।)
2. `input` step যোগ করে manual approval অনুভব করুন।
3. GitLab.com-এ free account খুলে repo import করুন, `.gitlab-ci.yml` দিয়ে lint ও test চালান।
4. একই pipeline তিনটি tool-এ লিখে পাশাপাশি তুলনা করুন। কোনটা আপনার কাছে সবচেয়ে পরিষ্কার লাগল?

---

[⬅ পূর্ববর্তী: GitHub Actions](11-cicd-github-actions.md) | [Course home](README.md) | [পরবর্তী: Cloud ও AWS Fundamentals ➡](13-cloud-aws-fundamentals.md)
