# 🚀 GitHub Actions CI/CD Demo

## 📌 Project Introduction

This project demonstrates a **basic but complete CI/CD flow using GitHub Actions**, Docker, and Kubernetes.
A static HTML application is containerized, pushed to Docker Hub, and automatically updated in a Kubernetes Deployment by modifying the image tag through the CI pipeline.

The focus of this project is **CI automation and image versioning**, not application complexity.

---

## 🛠️ Technologies Used

* **GitHub Actions** – CI pipeline automation
* **Docker** – Containerization and image builds
* **Docker Hub** – Image registry
* **Kubernetes** – Application deployment and service exposure
* **Apache HTTP Server (httpd)** – Static web hosting
* **HTML + JavaScript** – Demo application

---

## ✨ Features

* Automated Docker image build on every push to `main`
* Image versioning using `github.run_id`
* Automatic update of Kubernetes Deployment image tag
* Commit-back mechanism from CI to repository
* Simple Kubernetes Deployment and NodePort Service

---

## 🔄 The Process (Step-by-Step Flow)

1. **Code Change**

   * A change is pushed to the `main` branch (for example, updating the app version in HTML).

2. **CI Trigger**

   * GitHub Actions workflow is triggered on push.

3. **Docker Build & Push**

   * Docker image is built using `Dockerfile`
   * Image is tagged with `github.run_id`
   * Image is pushed to Docker Hub

4. **Kubernetes Manifest Update**

   * CI job updates the image tag in `k8s/deployment.yaml`
   * Uses `sed` to replace the existing image reference

5. **Commit Back to Repository**

   * Updated Kubernetes manifest is committed and pushed automatically
   * Repository always reflects the latest deployed image version

---

## 🧠 What I Learned

* How to structure a **clean GitHub Actions CI pipeline**
* Safe Docker image versioning using immutable tags
* Automating manifest updates without external CD tools
* Managing GitHub permissions for write access in CI
* Keeping CI responsibilities focused and minimal

---

## ♻️ Reusable / Design Concepts

* **Image immutability** using run-based tags
* **CI-driven manifest updates** instead of manual changes
* Separation of concerns between:

  * Build stage
  * Configuration update stage

These patterns can be reused in larger pipelines or extended into full CD systems.

---

## 📈 Overall Growth

This project strengthened my understanding of:

* Real-world CI workflows
* How CI pipelines interact with infrastructure configs
* Writing automation that keeps repositories deployment-ready
* Explaining CI/CD decisions clearly in interviews

---

## ▶️ Running the Project

* Build and push happens automatically via GitHub Actions
* Kubernetes manifests can be applied to any cluster
* Application is exposed via **NodePort**
* Access the app using the node IP and assigned port

---