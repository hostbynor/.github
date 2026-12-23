# HostByNor — Self-Hosted Cloud, DevOps & Full-Stack Engineering

> **Live Platform:** [hostbynor.id.vn](https://hostbynor.id.vn) · **Founded & Operated by:** [Trần Nhật Phúc (@Nor262)](https://github.com/Nor262) · **Contact:** `noir.phuc@gmail.com`

HostByNor is an independent engineering workspace and self-hosted K3s platform showcasing production-grade **GitOps**, **Zero-Trust Identity (OIDC/SSO)**, **Enterprise Networking**, and **End-to-End Web & Mobile Applications**.

---

## Services & Engineering Capabilities

- **Web & Full-Stack Application Development:** React 19, Next.js 15, TypeScript, NestJS, FastAPI, Spring Boot, PostgreSQL, MySQL, Redis/BullMQ.
- **Self-Hosted Hosting & Infrastructure:** Lightweight Kubernetes (K3s), Docker (multi-stage builds), Traefik Ingress, Nginx reverse proxy, automated backups, and Cloudflare Zero Trust edge.
- **CI/CD & GitOps Automation:** GitHub Actions → GHCR → automated Kustomize tag updates → ArgoCD App-of-Apps continuous delivery.
- **Identity & Network Security:** Authentik OIDC SSO (PKCE, ForwardAuth, Back-Channel Logout 1.0), Bitnami SealedSecrets, strict CSP/CORS headers, and Multi-Branch VPN/OSPF/ACL topologies.

---

## Platform Architecture (`hostbynor.id.vn`)

```text
Internet ──► Cloudflare Edge (Tunnel & Access) ──► Traefik Ingress (K3s)
                                                      ├──► Authentik SSO (auth.hostbynor.id.vn)
                                                      ├──► Portfolio (hostbynor.id.vn)
                                                      ├──► KaiwaTube (kaiwatube.hostbynor.id.vn)
                                                      └──► Boardgames (boardgames.hostbynor.id.vn)
                                                            ▲
GitHub Actions (Build & Push GHCR) ──► nor_server (GitOps) ◄── ArgoCD (Self-Heal & Prune)
```

---

## Featured Repositories & Live Showcase

### Infrastructure, Identity & Networking

| Project | Description | Links |
| :--- | :--- | :--- |
| **`nor-auth-ui`** | Custom Authentik Flow Executor UI with strict Nginx CSP & MFA support | [Repo](https://github.com/hostbynor/nor-auth-ui) · [Live](https://auth.hostbynor.id.vn) |
| **`enterprise-hybrid-cloud-network`** | Multi-Branch Hybrid Cloud Topology (Dual GRE/IPsec, Multi-Area OSPF, 10 VLANs ROAS, DMZ, ACL) | [Repo](https://github.com/hostbynor/enterprise-hybrid-cloud-network) |
| **`nor_server`** *(Private)* | K3s GitOps monorepo: ArgoCD App-of-Apps, Kustomize, SealedSecrets, Cloudflared, Authentik & Postgres backups | — |

### Web, Mobile & Full-Stack Production Apps

| Project | Stack | Links |
| :--- | :--- | :--- |
| **`KaiwaTube`** | React 19, TypeScript, Vite, SQLite, Gemini AI, Docker, K3s + Authentik OIDC | [Repo](https://github.com/hostbynor/KaiwaTube) · [Live](https://kaiwatube.hostbynor.id.vn) |
| **`boardgames`** | TypeScript Monorepo, WebSocket, Multi-stage Docker, K3s + Authentik OIDC | [Repo](https://github.com/hostbynor/boardgames) · [Live](https://boardgames.hostbynor.id.vn) |
| **`portfolio`** | React, TypeScript, Three.js, Nginx, Docker, GitHub Actions → K3s | [Repo](https://github.com/hostbynor/portfolio) · [Live](https://hostbynor.id.vn) |
| **`photobooth`** | Next.js 15, React 19, Tailwind CSS 4 browser webcam app | [Repo](https://github.com/hostbynor/photobooth) · [Live](https://photoboothbynor.vercel.app/) |
| **`Equipment Management System`** | NestJS + Prisma + MySQL (`FOR UPDATE`) + Redis/BullMQ + React/UmiJS Portal + Expo Android APK | [Backend](https://github.com/hostbynor/Backend_Equipment_Management_System) · [Web](https://github.com/hostbynor/RIPT1307-04-2026-Nhom05-KTHP) · [App](https://github.com/hostbynor/APP_Equipment_Management_System) · [Live](https://equipmentmanagementsystem.netlify.app/) |

### Selected Research & Contests (on [`@Nor262`](https://github.com/Nor262))

- **[`RIPT1305-BTL-Nhom06-ChuDe06`](https://github.com/Nor262/RIPT1305-BTL-Nhom06-ChuDe06):** Sync REST (FastAPI) vs Async RabbitMQ (Publisher Confirms, DLQ, Idempotency) + 9 automated Bash/Python benchmark suites.
- **[`ShiftGen---MoMo-Tech-Contest`](https://github.com/Nor262/ShiftGen---MoMo-Tech-Contest):** MoMo TrustLoop v2 — AI fraud-prevention workspace ([Live](https://momo-trustloop.vercel.app)).
- **`NCKH2026` (EmoHarmony, *Private*):** Student Research Grant `01-SV-2026-RIPT` — FastAPI, React 19, Privacy-by-Design, 23/23 Pytest unit tests.
