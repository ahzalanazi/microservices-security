# Microservices Security Research

## Securing Inter-Service Communication in Containerised Microservice Architectures

This repository contains the implementation and experimental evaluation associated with the research study:

**"Securing Inter-Service Communication in Containerised Microservice Architectures: A Comprehensive Practical and Experimental Study"**

The project investigates security risks affecting inter-service communication in containerised microservice architectures and evaluates a layered security framework designed to mitigate these risks.

The experimental environment uses Node.js, Express.js, Docker, Docker Compose, JSON Web Tokens (JWT), HTTPS, Nginx, OpenSSL, and mutual TLS (mTLS).

---

## Research Objective

The primary objective of this project is to experimentally evaluate the security of service-to-service communication in a containerised microservices environment.

The study follows a two-phase experimental methodology:

1. **Vulnerable Phase** — intentionally weakened security controls are deployed to demonstrate representative security weaknesses.
2. **Secure Phase** — layered security controls are introduced and the same security scenarios are evaluated after hardening.

This approach provides a controlled before-and-after comparison of the security posture of the microservices environment.

---

## System Architecture

The experimental environment consists of the following main components:

- **Authentication Service** — responsible for issuing service JWT tokens.
- **Order Service** — protected microservice responsible for validating service authentication.
- **API Gateway** — provides a centralized entry point and authentication enforcement.
- **Nginx Reverse Proxy** — provides HTTPS/TLS termination.
- **Attacker Module** — contains controlled security attack simulations.
- **Docker Compose** — orchestrates the containerised environment.
- **Certificate Infrastructure** — provides CA and service certificates for TLS and mTLS experiments.

### High-Level Communication Flow

```text
                         Client
                           |
                           v
                    +--------------+
                    | API Gateway  |
                    |    :5000     |
                    +------+-------+
                           |
                           v
                    +--------------+
                    | Order Service|
                    |    :4000     |
                    +------+-------+
                           ^
                           |
                    Service JWT
                           |
                    +------+-------+
                    | Auth Service |
                    |    :3000     |
                    +--------------+

                 Secure Transport Layer
                           |
                           v
                    +--------------+
                    |    Nginx     |
                    | HTTPS / TLS  |
                    +------+-------+
                           |
                           v
                    Mutual TLS (mTLS)
```

The secure configuration applies multiple independent controls rather than relying on a single authentication mechanism.

---

## Project Structure

```text
microservices-security/
│
├── auth-service/
│   ├── server-vulnerable.js
│   ├── server-secure.js
│   ├── package.json
│   └── Dockerfile
│
├── order-service/
│   ├── server-vulnerable.js
│   ├── server-secure.js
│   ├── package.json
│   └── Dockerfile
│
├── gateway/
│   ├── server.js
│   ├── package.json
│   └── Dockerfile
│
├── attacker/
│   ├── attack1-token-forgery-gen.js
│   ├── attack1-token-forgery.js
│   ├── attack2-brute-force.js
│   ├── attack3-replay.js
│   ├── attack4-weak-validation.js
│   ├── attack5-mtls-no-client-cert.js
│   ├── verify-mtls-success.js
│   ├── run-all-attacks.js
│   ├── package.json
│   └── package-lock.json
│
├── certs/
│   ├── generate-certs.sh
│   ├── ca.pem
│   ├── client.pem
│   ├── client.csr
│   ├── order.pem
│   └── order.csr
│
├── nginx/
│   └── nginx.conf
│
├── attacks.ps1
├── run-local-demo.js
├── docker-compose.vulnerable.yml
├── docker-compose.secure.yml
├── package.json
├── package-lock.json
├── LICENSE
└── README.md
```

### Certificate and Key Security

Private cryptographic keys are intentionally excluded from version control through the repository's `.gitignore` configuration.

Private files such as:

- `ca.key`
- `client.key`
- `order.key`

must never be committed to a public repository.

The certificate-generation script can be used to regenerate the required certificate material in a controlled environment.

---

## Experimental Methodology

The experimental evaluation is divided into two primary phases.

### Phase 1 — Vulnerable Configuration

The vulnerable configuration intentionally contains weakened security controls to provide a controlled environment for demonstrating security weaknesses.

The purpose of this phase is to establish a baseline for experimental comparison and is not intended to represent a production deployment.

### Phase 2 — Secure Configuration

The secure configuration introduces multiple security controls, including:

- JWT hardening
- Strict token validation
- Token expiration
- Issuer validation
- Audience validation
- Rate limiting
- Replay protection
- API Gateway enforcement
- HTTPS/TLS
- Mutual TLS authentication
- Environment-based secret configuration
- Zero-Trust security principles

---

## Security Attack Scenarios

The project evaluates five representative security attack scenarios affecting authentication and inter-service communication.

| # | Attack Scenario | Security Weakness | Mitigation |
|---|---|---|---|
| 1 | Token Forgery | Weak or exposed signing secret | JWT hardening and protected secret configuration |
| 2 | Brute Force | Excessive authentication attempts | Rate limiting |
| 3 | Replay Attack | Reuse of previously accepted tokens | Token expiration and replay protection |
| 4 | Weak JWT Validation | Insufficient JWT claim validation | Issuer, audience, expiration and identity validation |
| 5 | MITM / Service Impersonation | Lack of mutual service authentication | HTTPS/TLS and mutual TLS |

---

## Attack 1 — Token Forgery

This experiment demonstrates the consequences of weak JWT secret protection.

### Vulnerable Phase

An attacker attempts to generate a forged JWT using a known or exposed signing secret.

Expected behaviour:

```text
Forged token accepted
HTTP 200
VULNERABLE
```

### Secure Phase

The hardened implementation protects the signing secret and applies strict JWT validation.

Expected behaviour:

```text
Forged token rejected
HTTP 401
SECURE
```

### Related Files

```text
attacker/attack1-token-forgery-gen.js
attacker/attack1-token-forgery.js
```

---

## Attack 2 — Brute Force

This experiment performs repeated authentication attempts against the authentication endpoint.

### Vulnerable Phase

Repeated authentication attempts are allowed without effective rate limiting.

### Secure Phase

Rate limiting is applied to restrict repeated authentication requests.

Expected behaviour:

```text
HTTP 429
Too Many Requests
SECURE
```

### Related File

```text
attacker/attack2-brute-force.js
```

---

## Attack 3 — Replay Attack

This experiment evaluates whether a previously accepted authentication token can be reused.

### Vulnerable Phase

A previously accepted token may be replayed successfully.

### Secure Phase

Token expiration and replay protection mechanisms are introduced to reduce the possibility of repeated token use.

Expected behaviour:

```text
First request  -> ACCEPTED
Replay request -> BLOCKED
```

### Related File

```text
attacker/attack3-replay.js
```

---

## Attack 4 — Weak JWT Validation

This experiment demonstrates the risk of insufficient JWT claim and service-identity validation.

### Vulnerable Phase

Manipulated or insufficiently validated claims may be accepted.

### Secure Phase

The secure implementation validates relevant JWT properties, including:

- Signature
- Issuer
- Audience
- Expiration
- Service identity

Expected behaviour:

```text
Manipulated claims rejected
HTTP 403
SECURE
```

### Related File

```text
attacker/attack4-weak-validation.js
```

---

## Attack 5 — MITM / Service Impersonation

This experiment evaluates the protection provided by mutual TLS against unauthorized service communication and service impersonation.

### Vulnerable Phase

Service communication does not enforce strong mutual certificate-based identity verification.

### Secure Phase

The secure deployment introduces:

- HTTPS
- TLS certificates
- Mutual TLS authentication
- Certificate-based service identity
- Client certificate verification

Expected behaviour:

```text
Unauthorized client without valid certificate
-> Connection rejected

Authorized client with valid certificate
-> Connection accepted
```

### Related Files

```text
attacker/attack5-mtls-no-client-cert.js
attacker/verify-mtls-success.js
```

---

## Security Framework

The proposed security approach follows a layered security model:

```text
+--------------------------------------+
|       Zero-Trust Principles          |
+--------------------------------------+
|       API Gateway Security           |
+--------------------------------------+
|       HTTPS / TLS Protection         |
+--------------------------------------+
|       Mutual TLS (mTLS)              |
+--------------------------------------+
|       JWT Authentication             |
+--------------------------------------+
|       JWT Claim Validation           |
+--------------------------------------+
|       Token Expiration               |
+--------------------------------------+
|       Replay Protection              |
+--------------------------------------+
|       Rate Limiting                  |
+--------------------------------------+
|       Secret Management              |
+--------------------------------------+
```

The layered approach is intended to avoid relying on a single security mechanism and to provide multiple independent security controls.

---

## Technology Stack

| Component | Technology |
|---|---|
| Runtime | Node.js |
| Web Framework | Express.js |
| Authentication | JSON Web Tokens (JWT) |
| Containerisation | Docker |
| Orchestration | Docker Compose |
| API Gateway | Express.js |
| API Proxy | http-proxy-middleware |
| Reverse Proxy | Nginx |
| Transport Security | HTTPS / TLS |
| Service Authentication | Mutual TLS (mTLS) |
| Cryptography | OpenSSL |
| Testing | Node.js + PowerShell |

---

## Installation

### Prerequisites

The following software is required:

- Node.js
- npm
- Docker Desktop
- OpenSSL
- Git

### Install Dependencies

From the project root:

```bash
npm run install:all
```

This installs the dependencies for the authentication service, order service, gateway, and attacker modules.

---

## Local Demonstration

The project includes a local demonstration script:

```bash
node run-local-demo.js
```

The demonstration is designed to execute the experimental workflow and compare vulnerable and secure configurations.

---

## Docker Deployment

### Vulnerable Environment

Run:

```bash
docker-compose -f docker-compose.vulnerable.yml up --build
```

Alternatively, using the npm script:

```bash
npm run docker:vulnerable
```

### Secure Environment

First generate the required certificate material:

```bash
bash certs/generate-certs.sh
```

Alternatively:

```bash
npm run certs
```

Then start the secure environment:

```bash
docker-compose -f docker-compose.secure.yml up --build
```

Alternatively:

```bash
npm run docker:secure
```

---

## Running Security Tests

### Run All Attacks

```bash
npm run attack:all
```

or:

```bash
node attacker/run-all-attacks.js
```

### Attack 1 — Token Forgery

```bash
npm run attack:1
```

or:

```bash
node attacker/attack1-token-forgery.js
```

### Attack 2 — Brute Force

```bash
npm run attack:2
```

or:

```bash
node attacker/attack2-brute-force.js
```

### Attack 3 — Replay Attack

```bash
npm run attack:3
```

or:

```bash
node attacker/attack3-replay.js
```

### Attack 4 — Weak JWT Validation

```bash
npm run attack:4
```

or:

```bash
node attacker/attack4-weak-validation.js
```

### Attack 5 — mTLS Client-Certificate Test

```bash
node attacker/attack5-mtls-no-client-cert.js
```

### Verify Successful mTLS Authentication

```bash
node attacker/verify-mtls-success.js
```

---

## PowerShell Security Tests

The repository also contains PowerShell-based security test functions.

Load the module:

```powershell
. .\attacks.ps1
```

Then execute the available tests:

```powershell
Attack-TokenForgery
Attack-BruteForce
Attack-Replay -Token "<captured_jwt>"
Run-AllAttacks
```

---

## Service Endpoints

| Service | Port | Endpoint | Purpose |
|---|---:|---|---|
| Auth Service | 3000 | `POST /service-token` | Service authentication |
| Auth Service | 3000 | `GET /health` | Health check |
| Order Service | 4000 | `GET /orders` | Protected resource |
| Order Service | 4000 | `GET /health` | Health check |
| API Gateway | 5000 | `GET /orders` | Gateway-protected access |
| API Gateway | 5000 | `POST /auth/service-token` | Authentication through gateway |
| Nginx | 80/443 | HTTPS routes | Reverse proxy and TLS termination |

---

## Configuration

The secure Docker Compose configuration uses environment variables for security-sensitive configuration.

Example:

```text
JWT_SECRET=DEMO_SECURE_SECRET_CHANGE_ME
ORDER_SERVICE_SECRET=SecureOrderSecret!456
NODE_ENV=production
```

The values included in the repository are **demonstration values for the research environment only** and must not be treated as production secrets.

For a production deployment, secrets should be supplied through a dedicated secret-management mechanism rather than committed to source code or configuration files.

---

## Experimental Evaluation

The experiments compare the behaviour of the system before and after security hardening.

The evaluation focuses on:

- Attack success or failure
- HTTP response behaviour
- Authentication enforcement
- JWT validation
- Token expiration
- Replay prevention
- Rate limiting
- Service identity verification
- Transport security
- Mutual TLS authentication

The resulting observations are used to assess the effectiveness of the proposed layered security controls.

---

## Research Relevance

This implementation supports research into:

- Microservices Security
- Inter-Service Communication
- East-West Traffic Security
- Container Security
- JWT-Based Authentication
- Zero-Trust Architecture
- Service-to-Service Authentication
- TLS and Mutual TLS
- Security Threat Modelling
- Experimental Security Evaluation

---

## Security and Research Disclaimer

This repository is intended strictly for academic research, controlled experimentation, and security education.

The vulnerable configurations and attack scripts are deliberately implemented to reproduce security weaknesses within an isolated experimental environment.

**Do not deploy the vulnerable configuration in a production environment.**

All attack demonstrations should be performed only against systems for which appropriate authorization has been obtained.

---

## References

- NIST SP 800-207 — Zero Trust Architecture
- RFC 7519 — JSON Web Token (JWT)
- Docker Documentation
- Node.js Documentation
- Express.js Documentation
- OpenSSL Documentation
- Nginx Documentation

---

## License

This project is provided for academic and research purposes.

See the `LICENSE` file for the applicable license terms.