---
title: Introduction
---

# Introduction

Welcome to the RPCU documentation! This guide will help you understand, deploy, and operate this open source infrastructure platform.

## What is RPCU?

RPCU is a modern, open source infrastructure platform built on OpenStack, designed to provide enterprise-grade cloud services with multi-tenant capabilities. This platform enables organizations to deploy and manage their own private cloud infrastructure with complete control and transparency.

## Key Features

### OpenStack Foundation

RPCU leverages the power and maturity of OpenStack, one of the most widely adopted open source cloud platforms. This ensures stability, scalability, and a rich ecosystem of tools and integrations.

### Multi-Tenant Architecture

Complete isolation between tenants with:

- Dedicated virtual networks and security groups
- Independent resource quotas and management
- Separate authentication and authorization
- Isolated storage and compute resources

### Open Source First

Every component of RPCU is open source, providing:

- Full transparency and auditability
- No vendor lock-in
- Community-driven development
- Freedom to customize and extend

## The Repositories

Everything is described in Git, and each repository has one job. Most are named after Greek mythology.

| Repository                                       | What it holds                                                               | Applied by          |
| ------------------------------------------------ | --------------------------------------------------------------------------- | ------------------- |
| [Hephaestus](https://github.com/RPCU/hephaestus) | [Operating system](/operating-system/) of the servers and VM images (NixOS) | ginx, after a merge |
| [Argus](https://github.com/RPCU/argus)           | [Clusters](/gitops/), OpenStack, storage, Vault, monitoring                 | Flux                |
| [Atlas](https://github.com/RPCU/atlas)           | [Applications of the production cluster](/production/)                      | Flux                |
| [Hestia](https://github.com/RPCU/hestia)         | [Developer platform](/platform/)                                            | Flux                |
| [Chihiro](https://github.com/RPCU/chihiro)       | [Web interface](/workload-clusters/chihiro) to create clusters              | The platform        |
| [Hermes](https://github.com/RPCU/hermes)         | Moves the public IP address to a healthy server                             | Runs on the servers |
| [Aletheia](https://github.com/RPCU/aletheia)     | This documentation                                                          | GitHub Pages        |

## Where to Start

- **New here?** [Onboarding](/onboarding/)
- **Adding an application?** [Production](/production/adding-an-app)
- **Something is broken?** [Troubleshooting](/operations/troubleshooting)
- **Lost some data?** [Restoring a backup](/backups/restore)
