---
stepsCompleted:
  - step-01-init
  - step-02-discovery
  - step-03-success
  - step-04-journeys
  - step-05-domain
  - step-06-innovation
  - step-07-project-type
  - step-08-scoping
  - step-09-functional
  - step-10-nonfunctional
  - step-11-polish
  - step-12-complete
inputDocuments:
  - path: '_bmad-output/analysis/brainstorming-session-2026-01-18.md'
    type: brainstorming
    loaded: true
documentCounts:
  briefs: 0
  research: 0
  brainstorming: 1
  projectDocs: 0
workflowType: 'prd'
projectType: 'greenfield'
classification:
  projectType: saas_b2b
  domain: general
  complexity: medium
  projectContext: greenfield
lastEdited: '2026-01-19'
editHistory:
  - date: '2026-01-19'
    changes: 'Updated Shadow Cloud detection to use dynamic S3 state discovery instead of local files. Enhanced AWS authentication requirements.'
---

# Product Requirements Document - Oxide

**Author:** Glutenfree
**Date:** 2026-01-18

## Executive Summary

Oxide is an open-source, CLI-first AWS cost optimization tool designed for developers and DevOps engineers. Unlike traditional SaaS platforms that require complex onboarding, Oxide runs locally, providing on-demand cost analysis, "Shadow Cloud" detection (comparing **S3-hosted** Terraform state vs. actual AWS resources), and machine-learning-powered resizing recommendations.

**Core Value Proposition:**
- **Zero-Friction Visibility:** Instant cost analysis from the terminal without SaaS onboarding.
- **Shadow Cloud Detection:** Unique capability to identify "orphan" resources created outside of Infrastructure-as-Code by analyzing remote states.
- **Developer-Centric:** Built for the terminal, integrating naturally into DevOps workflows and CI/CD pipelines.

---

## Success Criteria

### User Success
- **Primary Success Moment:** L'utilisateur économise de l'argent sur sa facture AWS dès la première utilisation.
- **Success Metric:** Pourcentage d'économies identifiées par rapport à la facture totale.
- **Time to Value:** Rapide (minutes), variable selon la taille de l'infrastructure.

### Business Success
- **Model:** Open source (Apache-2.0), gratuit pour V1. Monétisation potentielle (SaaS/Enterprise) en V2+.
- **Community Metrics:** Croissance des GitHub stars, nombre d'utilisateurs actifs, et volume total d'économies générées.
- **Long-term Goal:** Intégration GreenOps (empreinte carbone) pour lier économie financière et écologique.

### Technical Success
- **Coverage:** Support de tous les services AWS générant des coûts (y compris Lambda, S3, EC2, RDS).
- **Performance:** Analyse rapide et non-intrusive (minutes, pas heures).
- **Security:** Zero-trust architecture (credentials locaux, pas d'exfiltration de données).

---

## Product Scope

### MVP - Minimum Viable Product (V1)
**Focus:** "Problem-Solving MVP" for single-user DevOps/Developers.
- **Interface:** CLI (Typer) pour analyse on-demand.
- **Scope:** Single AWS account analysis.
- **Core Features:**
  - Coûts détaillés par service et ressource.
  - Recommandations d'économies avec montant $ exact.
  - **Détection Shadow Cloud (comparaison Remote Terraform state vs AWS).**
  - **Scan automatique des buckets S3 pour identifier les tfstates.**
  - Drill-down hiérarchique (Service → Ressource).
  - Support Reserved Instances & Savings Plans basics.

### Growth Features (V1.x / V2)
- **Interface:** Dashboard HTMX pour visualisation avancée.
- **Scope:** Multi-account support (~300 comptes organization).
- **Features:**
  - ML/IA pour pattern detection et rightsizing avancé.
  - GreenOps / Carbon Footprint estimation.
  - SaaS platform foundation (multi-tenancy prep).

### Vision (Future)
- **Automation:** Autopilot remediation (actions automatiques safe).
- **Advanced FinOps:** RI Marketplace / Rotation automatique.
- **Integration:** CI/CD gates (bloquer les déploiements coûteux).
- **Collaboration:** Notifications Slack/Teams intégrées.

---

## User Journeys

### Journey 1: Daily Cost Check (Primary User - Success Path)
**Persona:** Glutenfree, DevOps passionné gérant ~10 comptes AWS.
**Scenario:** Lundi matin, quick check des coûts avant de commencer la journée.
1. Lance `oxide scan --account my-side-project`.
2. Voit un breakdown des coûts par service en 30 secondes.
3. Lance `oxide recommend`.
4. Découvre une instance EC2 oubliée ($47/mo) et la termine immédiatement.
**Result:** Satisfaction immédiate, économie réalisée, confiance accrue dans son infra.

### Journey 2: Shadow Cloud Discovery (Primary User - Edge Case)
**Persona:** Glutenfree, auditant un compte "lab" expérimental.
**Scenario:** Suspicion de ressources créées manuellement (ClickOps).
1. **S'authentifie via `aws sso login` ou vérifie ses variables d'env AWS.**
2. **Lance `oxide scan --account lab --shadow-cloud`.**
3. **Oxide scanne les buckets S3 du compte, identifie les fichiers `.tfstate` pertinents, et compare l'état AWS réel avec ces states distants.**
4. Rapport affiche 12 ressources "orphelines" (Security Groups, EBS non attachés, NAT Gateway) non présentes dans les states Terraform S3.
**Result:** Nettoyage des ressources inutiles. Infra 100% IaC-compliant.

### Journey 3: Open Source Contributor (Community User)
**Persona:** Alex, développeur Python cherchant un outil FinOps.
**Scenario:** Découverte du projet sur GitHub.
1. Lit le README clair et concis.
2. Installe via `pip install oxide`.
3. Lance sur son compte perso, identifie une amélioration pour Lambda.
4. Soumet une PR grâce aux contribution guidelines claires.
**Result:** Devient contributeur actif, évangélise l'outil.

### Journey 4: CI/CD Integration (Operations/Automation)
**Persona:** Glutenfree, automatisant la surveillance.
**Scenario:** Configuration d'un scan quotidien automatique.
1. Crée une GitHub Action avec `oxide scan --json`.
2. Le scan tourne chaque matin à 9h.
3. Si des anomalies ou opportunités > $50 sont détectées, poste une alerte.
**Result:** Visibilité continue sans effort manuel. Dérives détectées tôt.

---

## Functional Requirements

### Authentication & Configuration
- **FR1:** User can authenticate to AWS using local credentials (**verified on startup** via env vars, profiles, or **SSO/AssumeRole**).
- **FR2:** User can specify which AWS account to analyze via CLI argument.
- **FR3:** System **automatically discovers** Terraform state files in S3 buckets within the target account.
- **FR3b:** User can optionally filter/select specific S3 buckets for state retrieval.

### Cost Analysis & Reporting
- **FR4:** User can trigger an on-demand cost analysis scan for a single AWS account.
- **FR5:** User can view costs breakdown by AWS service.
- **FR6:** User can drill-down from service level to individual resource level.
- **FR7:** User can view cost data for all AWS services that generate costs.
- **FR8:** User can see the exact dollar amount for each resource and service.

### Recommendations & Optimization
- **FR9:** User can receive recommendations for cost optimization.
- **FR10:** User can see the exact dollar amount of potential savings per recommendation.
- **FR11:** System can detect idle resources (unused EC2, unattached EBS, unattached EIPs).
- **FR12:** System can detect oversized resources based on utilization metrics.
- **FR13:** System can suggest rightsizing for EC2 instances based on usage patterns.
- **FR14:** System can suggest rightsizing for Lambda functions (memory/timeout).
- **FR15:** System can identify S3 optimization opportunities (storage class, lifecycle).

### Shadow Cloud Detection
- **FR16:** User can compare AWS actual state against **remote** Terraform states discovered in S3.
- **FR17:** System can identify resources that exist in AWS but not in Terraform (orphans).
- **FR18:** System can classify resources as IaC-managed or ClickOps-created.
- **FR19:** User can view a report of Shadow Cloud resources with associated costs.
- **FR19b:** System can list and analyze Terraform state files found in S3 buckets.

### Reserved Instances & Savings Plans
- **FR20:** User can view current Reserved Instances inventory and their utilization rate.
- **FR21:** User can view current Savings Plans and their coverage.
- **FR22:** System can identify On-Demand instances with stable usage patterns suitable for RI.
- **FR23:** System can calculate potential savings from RI purchase (vs On-Demand).
- **FR24:** System can recommend specific RI purchases with ROI and payback period.
- **FR25:** System can recommend Savings Plans coverage with projected savings.
- **FR26:** User can see RI expiration dates for planning renewals.

### Output & Integration
- **FR27:** User can output results in JSON format for automation/parsing.
- **FR28:** User can output results in human-readable table format.
- **FR29:** CLI returns appropriate exit codes for CI/CD integration (0 = success, non-zero = issues found).
- **FR30:** CLI supports non-interactive mode for automated pipelines.

### Installation & Documentation
- **FR31:** User can install Oxide via pip (`pip install oxide`).
- **FR32:** User can access clear README documentation with quick-start guide.
- **FR33:** Contributors can access contribution guidelines (CONTRIBUTING.md).
- **FR34:** User can view CLI help for all commands and options.

### Data Persistence
- **FR35:** System can cache scan results locally (SQLite) for historical comparison.
- **FR36:** User can view trends/comparison with previous scans.

---

## Non-Functional Requirements

### Performance & Reliability
- **NFR1:** Scans must complete in reasonable time (minutes, not hours) for typical infrastructures.
- **NFR2:** CLI must handle AWS rate limiting gracefully (exponential backoff).
- **NFR3:** CLI must use consistent exit codes for reliable automation.

### Security
- **NFR4:** **Zero Knowledge:** AWS credentials never leave the user's local environment.
- **NFR5:** Authentication uses standard AWS IAM AssumeRole patterns or SSO profiles.
- **NFR6:** Target IAM roles require Read-Only permissions only.
- **NFR6b:** Scan requires `s3:ListBucket` and `s3:GetObject` permissions for Terraform state analysis in Shadow Cloud mode.
- **NFR7:** No sensitive infrastructure data is transmitted to external servers.

### Compatibility & Integration
- **NFR8:** Support for latest stable AWS APIs.
- **NFR9:** Support for Terraform state v4 format.
- **NFR10:** Output JSON must follow a stable, documented schema for downstream consumers.

---

## Innovation & Competitive Advantage

### Primary Innovations
1. **Shadow Cloud Detection:** Comparison of "AWS Reality" vs "Terraform Intent" (via **Dynamic S3 Analysis**) to find hidden costs.
2. **ML-Powered Rightsizing (V1.x):** Using Machine Learning to detect complex usage patterns beyond simple static thresholds.

### Technical Differentiators
- **CLI-First Architecture:** Designed for where developers live (the terminal), not a web dashboard.
- **Open Source:** Transparent, extensible, and community-driven (vs proprietary SaaS).
- **Privacy-Centric:** Local analysis ensures sensitive infrastructure data stays private.

---

## Technical Architecture & Constraints

### V1 Architecture (CLI)
- **Runtime:** Python 3.12+ (Typer framework).
- **Storage:** Local SQLite for cache and history.
- **AWS Interaction:** Boto3 with AssumeRole support.
- **IaC Parsing:** Direct parsing of Terraform state files (**S3-fetched**).

### Future SaaS Considerations (V2+)
- **Backend:** FastAPI.
- **Frontend:** HTMX dashboard.
- **Multi-tenancy:** Logical isolation by Organization ID.
- **License:** Apache-2.0 ensures open core capability.
