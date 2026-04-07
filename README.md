# Symplichain Hackathon – CI/CD Pipeline

This repository contains the GitHub Actions workflow created as part of the Symplichain Software Engineering Intern Hackathon.

## 🚀 What this does

- Automatically deploys code on push
- Deploys to staging when pushed to `staging` branch
- Deploys to production when pushed to `main` branch

## ⚙️ Tech Stack

- Django (Backend)
- React (Frontend)
- AWS EC2 (Deployment)
- AWS S3 (Static files)
- GitHub Actions (CI/CD)

## 📂 Structure

.github/workflows/deploy.yml → CI/CD pipeline configuration

## 💡 Notes

This is a demonstration workflow and may require AWS credentials and server setup to run in a real environment.