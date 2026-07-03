# Awesome SaaS Engineering [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

> A curated list of resources for **building and running a SaaS** — architecture, auth, payments, deployment, monitoring, and incident response.

Every section links to an in-depth, step-by-step **[playbook](https://saasplaybooks.dev)** plus hand-picked official docs and references.

## Contents

- [Foundations](#foundations)
- [Auth](#auth)
- [Payments](#payments)
- [Deployment](#deployment)
- [Monitoring](#monitoring)
- [Fix Issues](#fix-issues)
- [Production Checklist](#production-checklist)

## 🏗️ Foundations

Start with the core building blocks of your SaaS. · [Browse all →](https://saasplaybooks.dev/category/foundations)

**Playbooks**

- [SaaS Architecture Overview (From MVP to Production)](https://saasplaybooks.dev/playbook/saas-architecture-overview)
- [Choosing a Tech Stack for a Small SaaS](https://saasplaybooks.dev/playbook/choosing-tech-stack)
- [Structuring a Flask/FastAPI SaaS Project](https://saasplaybooks.dev/playbook/structuring-flask-fastapi-project)
- [Environment Variables and Secrets Management](https://saasplaybooks.dev/playbook/env-vars-secrets-management)
- [Database Design for SaaS Applications](https://saasplaybooks.dev/playbook/database-design)
- [Multi-Tenant vs Single-Tenant Architecture](https://saasplaybooks.dev/playbook/multi-tenant-vs-single-tenant)
- [Handling Background Jobs (Celery / RQ)](https://saasplaybooks.dev/playbook/handling-background-jobs)
- [File Storage Strategy (Local vs S3)](https://saasplaybooks.dev/playbook/file-storage-strategy)
- [SaaS Folder Structure Best Practices](https://saasplaybooks.dev/playbook/folder-structure-best-practices)
- [Development vs Production Environments](https://saasplaybooks.dev/playbook/dev-vs-prod-environments)

**Tools & references**

- [The Twelve-Factor App](https://12factor.net)
- [Awesome Scalability](https://github.com/binhnguyennus/awesome-scalability)
- [PostgreSQL Documentation](https://www.postgresql.org/docs/)
- [Mautic](https://www.mautic.org) - Open-source marketing automation platform for growth teams, campaigns, segmentation, and customer journeys.

## 🔐 Auth

User authentication and account systems. · [Browse all →](https://saasplaybooks.dev/category/auth)

**Playbooks**

- [Implement User Authentication (Login/Register)](https://saasplaybooks.dev/playbook/implement-user-auth)
- [Password Hashing and Security Best Practices](https://saasplaybooks.dev/playbook/password-hashing-security)
- [Email Verification Flow (Step-by-Step)](https://saasplaybooks.dev/playbook/email-verification-flow)
- [Password Reset Flow Implementation](https://saasplaybooks.dev/playbook/password-reset-flow)
- [Session Management vs JWT (When to Use What)](https://saasplaybooks.dev/playbook/session-vs-jwt)
- [OAuth Login (Google/GitHub) Setup](https://saasplaybooks.dev/playbook/oauth-login-setup)
- [Role-Based Access Control (RBAC)](https://saasplaybooks.dev/playbook/role-based-access-control)
- [Protecting Routes and APIs](https://saasplaybooks.dev/playbook/protecting-routes-apis)
- [Handling User Logout Correctly](https://saasplaybooks.dev/playbook/handling-user-logout)
- [Common Auth Bugs and Fixes](https://saasplaybooks.dev/playbook/common-auth-bugs-fixes)

**Tools & references**

- [OWASP Authentication Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Authentication_Cheat_Sheet.html)
- [OAuth 2.0](https://oauth.net/2/)
- [JWT Introduction](https://jwt.io/introduction)

## 💳 Payments

Billing, subscriptions, and payment flows. · [Browse all →](https://saasplaybooks.dev/category/payments)

**Playbooks**

- [Stripe Subscription Setup (Step-by-Step)](https://saasplaybooks.dev/playbook/stripe-subscription-setup)
- [Handling Webhooks Correctly](https://saasplaybooks.dev/playbook/handling-webhooks)
- [Managing Subscription States](https://saasplaybooks.dev/playbook/managing-subscription-states)
- [Free Trials and Upgrade Flow](https://saasplaybooks.dev/playbook/free-trials-upgrade-flow)
- [Cancel and Resume Subscriptions](https://saasplaybooks.dev/playbook/cancel-resume-subscriptions)
- [Handling Failed Payments](https://saasplaybooks.dev/playbook/handling-failed-payments)
- [Pricing Page Implementation](https://saasplaybooks.dev/playbook/pricing-page-implementation)
- [Usage-Based Billing Basics](https://saasplaybooks.dev/playbook/usage-based-billing)
- [Preventing Payment Fraud](https://saasplaybooks.dev/playbook/preventing-payment-fraud)
- [Common Payment Integration Bugs](https://saasplaybooks.dev/playbook/common-payment-bugs)

**Tools & references**

- [Stripe Documentation](https://stripe.com/docs)
- [Stripe Billing](https://stripe.com/docs/billing)
- [Stripe Webhooks Guide](https://stripe.com/docs/webhooks)

## 🚀 Deployment

Ship your SaaS to production. · [Browse all →](https://saasplaybooks.dev/category/deployment)

**Playbooks**

- [Deploy SaaS with Nginx + Gunicorn](https://saasplaybooks.dev/playbook/deploy-nginx-gunicorn)
- [Docker Production Setup for SaaS](https://saasplaybooks.dev/playbook/docker-production-setup)
- [CI/CD Pipeline for SaaS Deployment](https://saasplaybooks.dev/playbook/cicd-pipeline)
- [Environment Setup on VPS](https://saasplaybooks.dev/playbook/vps-environment-setup)
- [HTTPS Setup (Let’s Encrypt)](https://saasplaybooks.dev/playbook/https-setup-letsencrypt)
- [Domain and DNS Configuration](https://saasplaybooks.dev/playbook/domain-dns-configuration)
- [Static and Media File Handling](https://saasplaybooks.dev/playbook/static-media-file-handling)
- [Database Migration Strategy](https://saasplaybooks.dev/playbook/database-migration-strategy)
- [Zero Downtime Deployment](https://saasplaybooks.dev/playbook/zero-downtime-deployment)
- [Scaling Basics (Vertical & Horizontal)](https://saasplaybooks.dev/playbook/scaling-basics)

**Tools & references**

- [Docker Documentation](https://docs.docker.com)
- [Let's Encrypt](https://letsencrypt.org)
- [Nginx Documentation](https://nginx.org/en/docs/)

## 📊 Monitoring

Track, debug, and maintain your app. · [Browse all →](https://saasplaybooks.dev/category/monitoring)

**Playbooks**

- [Logging Setup (Application + Server)](https://saasplaybooks.dev/playbook/logging-setup)
- [Error Tracking with Sentry](https://saasplaybooks.dev/playbook/error-tracking-sentry)
- [Uptime Monitoring Setup](https://saasplaybooks.dev/playbook/uptime-monitoring-setup)
- [Metrics and Performance Monitoring](https://saasplaybooks.dev/playbook/metrics-performance-monitoring)
- [Alerting System Setup](https://saasplaybooks.dev/playbook/alerting-system-setup)
- [Debugging Production Issues](https://saasplaybooks.dev/playbook/debugging-production-issues)
- [Tracking User Activity](https://saasplaybooks.dev/playbook/tracking-user-activity)
- [Database Performance Monitoring](https://saasplaybooks.dev/playbook/database-performance-monitoring)
- [API Monitoring and Rate Limits](https://saasplaybooks.dev/playbook/api-monitoring-rate-limits)
- [Incident Response Playbook](https://saasplaybooks.dev/playbook/incident-response-playbook)

**Tools & references**

- [Sentry Documentation](https://docs.sentry.io)
- [Prometheus](https://prometheus.io)
- [Google SRE Book](https://sre.google/books/)

## 🔴 Fix Issues

Solve common SaaS problems quickly. · [Browse all →](https://saasplaybooks.dev/category/fix-issues)

**Playbooks**

- [502 Bad Gateway Fix Guide](https://saasplaybooks.dev/playbook/502-bad-gateway-fix)
- [App Crashes on Deployment](https://saasplaybooks.dev/playbook/app-crashes-on-deployment)
- [Static Files Not Loading](https://saasplaybooks.dev/playbook/static-files-not-loading)
- [Media Uploads Not Working](https://saasplaybooks.dev/playbook/media-uploads-not-working)
- [Database Connection Errors](https://saasplaybooks.dev/playbook/database-connection-errors)
- [Background Jobs Not Running](https://saasplaybooks.dev/playbook/background-jobs-not-running)
- [Email Not Sending](https://saasplaybooks.dev/playbook/email-not-sending)
- [Payment Webhooks Failing](https://saasplaybooks.dev/playbook/payment-webhooks-failing)
- [Session/Auth Issues in Production](https://saasplaybooks.dev/playbook/session-auth-issues)
- [High CPU / Memory Usage](https://saasplaybooks.dev/playbook/high-cpu-memory-usage)

**Tools & references**

- [Gunicorn Documentation](https://docs.gunicorn.org)
- [Nginx Debugging](https://nginx.org/en/docs/debugging_log.html)

## 🟡 Production Checklist

Ensure your SaaS is production-ready. · [Browse all →](https://saasplaybooks.dev/category/checklist)

**Playbooks**

- [SaaS Production Checklist](https://saasplaybooks.dev/playbook/saas-production-checklist)
- [Security Checklist](https://saasplaybooks.dev/playbook/security-checklist)
- [Deployment Checklist](https://saasplaybooks.dev/playbook/deployment-checklist)
- [Auth System Checklist](https://saasplaybooks.dev/playbook/auth-system-checklist)
- [Payment System Checklist](https://saasplaybooks.dev/playbook/payment-system-checklist)
- [Monitoring Checklist](https://saasplaybooks.dev/playbook/monitoring-checklist)
- [Performance Checklist](https://saasplaybooks.dev/playbook/performance-checklist)
- [Backup and Recovery Checklist](https://saasplaybooks.dev/playbook/backup-recovery-checklist)
- [Compliance Basics Checklist](https://saasplaybooks.dev/playbook/compliance-basics-checklist)
- [Launch Checklist](https://saasplaybooks.dev/playbook/launch-checklist)

**Tools & references**

- [OWASP ASVS](https://owasp.org/www-project-application-security-verification-standard/)
- [12-Factor: Dev/Prod Parity](https://12factor.net/dev-prod-parity)

## Contributing

Found a great resource or spotted something out of date? Open a pull request or issue. Keep entries high-signal and vendor-neutral where possible.

---

<sub>Part of <a href="https://saasplaybooks.dev">SaaS Builder Playbooks</a> — 70 step-by-step playbooks for building, shipping, and running a SaaS. Maintained by <a href="https://github.com/saas-playbooks">@saas-playbooks</a>.</sub>
