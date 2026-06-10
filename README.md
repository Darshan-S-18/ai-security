# THE BEAST CURRICULUM: Security Engineering Mastery in 12 Months
### Darshan's Path to AI Security Researcher / DevSecOps Engineer / AppSec Lead

---

## Target Roles This Curriculum Unlocks

| Role | Companies | Salary Band (INR/USD) |
|---|---|---|
| AI Security Researcher | Qualys, OpenAI, Google, Microsoft, Anthropic | ₹35–80L / $150–300K |
| LLM Red Team Engineer | HiddenLayer, Mindgard, Scale AI, 10a Labs | $130–220K |
| DevSecOps Engineer | Razorpay, PhonePe, Flipkart, any fintech | ₹25–55L |
| Product Security Engineer | Atlassian, Cloudflare, CRED, Zepto | ₹30–60L |
| AppSec Lead / Consultant | SISA-tier, Big4, startups | ₹25–50L |

---

## Your Current Assets (Skip-ahead advantages)
- Web/API/Mobile pentest background → skip OWASP basics, go straight to tooling depth
- Banking/fintech domain → direct advantage in AI security for financial AI systems
- Bug bounty (Netflix, NASA) → mindset already adversarial, just redirect it at AI
- AES-128/256 reverse engineering → cryptographic instincts are rare, leverage them
- Python scripting baseline → accelerate immediately to automation

---

## 12-Month Phase Map

```
M1–3:  DevSecOps Core  →  CI/CD + SAST + Container + IaC Security
M4–6:  AppSec Depth    →  Advanced DAST + Threat Modeling + ML Foundations
M7–9:  AI/LLM Combat   →  OWASP LLM10 + Adversarial ML + RAG/Agent Security
M10–12: Expert Tier    →  Red Team Automation + Research + CVDs + Certs
```

---

# PHASE 1: DevSecOps Foundation + Pipeline Security
## Months 1–3

---

## Month 1: CI/CD Security, SAST, and Secrets Management

### Core Concepts to Master
- Shift-left security architecture — why fixing at commit time is 100x cheaper than post-prod
- Pre-commit hooks as the first line of automated defense
- SAST: what it catches, what it misses, false positive management
- Secrets in code — the #1 cause of critical breaches in modern engineering orgs
- Dependency confusion attacks, typosquatting, and supply-chain SAST

### CI/CD Security — Deep Technical Skills
- GitHub Actions security: `GITHUB_TOKEN` scope hardening, workflow permissions, artifact poisoning, action pinning by SHA (not tag)
- GitLab CI security: job token abuse, CI/CD variable exposure, protected runners
- Jenkins security: script approval model, CSRF, exposed build logs
- Pipeline injection: how malicious PRs can hijack CI systems
- OIDC-based cloud auth from pipelines (no long-lived secrets)

### Tools — SAST
| Tool | What It Does | Language Coverage | Use Case |
|---|---|---|---|
| **Semgrep** | Pattern-based AST scanner, write custom rules | 30+ languages | CI/CD-native, best for custom rules |
| **CodeQL** | Semantic analysis, GitHub native, dataflow tracking | 10+ languages | High-accuracy, slow — run on PR |
| **SonarQube** | Code quality + security, dashboard for teams | 30+ languages | Central AppSec visibility |
| **Bandit** | Python-specific SAST | Python only | Fast, integrate in every Python repo |
| **Brakeman** | Rails-specific SAST | Ruby | Rails API targets |
| **Gosec** | Go security scanner | Go | Go microservices |
| **Checkmake** | Makefile security | Makefiles | DevOps pipeline hardening |

### Tools — Secrets Scanning
| Tool | Mechanism | When to Use |
|---|---|---|
| **TruffleHog v3** | Entropy + regex + verified secrets via API calls | Pre-commit + CI + historical repo scan |
| **GitLeaks** | Pattern-matching, fast, TOML config | Pre-commit hook (fastest option) |
| **Detect-secrets** | Baseline-based, tracks new violations | Large repos with legacy secrets |
| **GitGuardian** | SaaS, real-time push protection, verified checks | Team-level secret monitoring |
| **Talisman** | Pre-push hook, blocks commits with creds | Developer laptop enforcement |

### Tools — Dependency / SCA Scanning
| Tool | Ecosystem Coverage | Output Format |
|---|---|---|
| **Snyk** | npm, pip, Maven, Go, Docker, IaC | SARIF, JSON, SBOM |
| **OWASP Dependency-Check** | Java, .NET, Python, Ruby, Node | HTML, XML |
| **Dependabot** | GitHub-native | PRs auto-created |
| **Socket.dev** | npm behavior analysis (supply chain) | Risk scores per package |
| **OSV-Scanner** | Google OSV database, all ecosystems | JSON |
| **pip-audit** | Python packages only | Terminal, CI-ready |

### Practical Lab Projects — Month 1
1. Build a complete GitHub Actions security pipeline: Semgrep + GitLeaks + Snyk in one workflow. Handle false positives with `.semgrepignore` and baseline files.
2. Run TruffleHog on 3 public GitHub repos. Find real exposed secrets. Write a disclosure report (practice CVD workflow).
3. Write 5 custom Semgrep rules targeting: hardcoded JWT secrets, insecure `eval()` use, SQL concatenation, unsafe pickle deserialization, Flask debug mode.
4. Set up SonarQube locally with Docker, connect it to a sample Java/Python app, interpret the security hotspots dashboard.
5. Simulate a dependency confusion attack in a test environment using a private pip package name.

### Reading
- SLSA Framework (slsa.dev) — supply chain levels
- Google's "Know, Prevent, Fix" — secrets in code
- GitHub Actions Security Hardening Guide (official)
- CISA "Defending CI/CD Environments" advisory

---

## Month 2: Container Security + Kubernetes Hardening

### Core Concepts to Master
- Linux kernel primitives that make containers work: namespaces, cgroups, capabilities, seccomp, AppArmor/SELinux
- Attack surface of Docker: daemon socket exposure, privileged containers, escape paths
- Kubernetes RBAC design — principle of least privilege in a distributed system
- Admission control: the last enforcement gate before a pod runs
- Runtime threat detection: what Falco catches that image scanning misses

### Container Security Deep Dive
- Dockerfile hardening: non-root user, minimal base images (`distroless`, `scratch`), `COPY --chown`, multi-stage builds, no secrets in layers
- Docker socket (`/var/run/docker.sock`) exposure = root on the host — enumerate this in every pentest
- Container escape techniques: `--privileged` flag, hostPID/hostNetwork, writable `/proc`, SUID binaries
- Image layer analysis: what `docker history` and layer inspection reveals

### Tools — Container Image Scanning
| Tool | Engine | Strengths |
|---|---|---|
| **Trivy** (Aqua) | Vulnerability DB + secrets + misconfig | All-in-one, fastest, SBOM generation |
| **Grype** (Anchore) | Vulnerability DB | Clean output, pairs with Syft for SBOM |
| **Docker Scout** | Docker Hub integrated | Native Docker CLI experience |
| **Clair** | CoreOS/Quay | API-driven, good for custom pipelines |
| **Anchore Enterprise** | Commercial, policy-based | Enterprise gate: block bad images from registry |

### Tools — Kubernetes Security
| Tool | Category | What It Checks |
|---|---|---|
| **kube-bench** | CIS Benchmark | Node, API server, etcd, kubelet hardening |
| **Kubescape** | Multi-framework | NSA/CISA K8s hardening, MITRE ATT&CK |
| **Polaris** | Best practices | Deployment config quality (resources, security context) |
| **kube-hunter** | Active pentest | Remote/in-cluster K8s vulnerability scanning |
| **rbac-tool** | RBAC analysis | Who can do what in a cluster |
| **Pluto** | Deprecated API detection | Upgrade readiness, security-relevant APIs |
| **Falco** | Runtime detection | Syscall-level anomaly detection via eBPF/kernel module |
| **Tracee** | Runtime analysis | eBPF-based, Aqua's alternative to Falco |

### Admission Controllers
- **OPA/Gatekeeper**: Write Rego policies — block privileged containers, enforce image registries, require resource limits. This is a critical skill.
- **Kyverno**: YAML-native policy, easier to write than Rego for most K8s cases.
- **Conftest**: Test K8s manifests, Terraform, Dockerfile, Helm charts against OPA policies.

### Service Mesh Security
- **Istio**: mTLS between pods, AuthorizationPolicy, PeerAuthentication — zero-trust network at the workload level
- **Linkerd**: Lighter alternative, automatic mTLS
- Know how to audit Istio configs for authorization policy bypasses

### Image Signing + Supply Chain
- **Cosign** (Sigstore): Sign container images with OIDC-bound keys (keyless signing)
- **Rekor**: Transparency log for software artifacts
- **Syft**: Generate SBOMs in CycloneDX and SPDX format from images and filesystems
- **in-toto**: Software supply chain attestation framework

### Practical Lab Projects — Month 2
1. Build a deliberately insecure Docker environment: `--privileged` container, exposed Docker socket. Execute container escape. Document the attack chain.
2. Deploy a K8s cluster (use `kind` or `k3s` locally), run kube-bench, fix all CRITICAL findings. Rerun and verify score improvement.
3. Write 3 Kyverno policies: (a) deny `privileged: true`, (b) enforce non-root UID, (c) require specific image registry prefix.
4. Set up Falco in a cluster, trigger a detection rule by running `kubectl exec` into a pod and doing something suspicious. Tune a custom rule.
5. Build a full container security pipeline: Trivy image scan → Cosign sign → OPA policy gate → push to registry.

---

## Month 3: Cloud Security (AWS) + Infrastructure as Code Security

### Core Concepts to Master
- AWS shared responsibility model — what you own, what AWS owns
- IAM privilege escalation paths — the most common source of cloud breaches
- CSPM vs. CWPP vs. CNAPP — understanding the cloud security product landscape
- Terraform state file as a security artifact: secrets, resource configs, attack surface
- Drift detection: when real infra diverges from IaC declarations

### AWS Security Services (Know These Cold)
| Service | Function | Security Use |
|---|---|---|
| **GuardDuty** | ML-based threat detection | Detect crypto mining, exfil, recon |
| **SecurityHub** | Aggregated findings | Central view of AWS + third-party alerts |
| **IAM Access Analyzer** | External access analysis | Find resources exposed to internet/other accounts |
| **CloudTrail** | API audit log | Forensics, compliance, threat hunting |
| **Config** | Resource inventory + rules | Drift detection, compliance checks |
| **Macie** | S3 PII/sensitive data discovery | Classify data in buckets |
| **Inspector v2** | Vulnerability scanning for EC2/Lambda/ECR | CVE scanning at AWS-native level |
| **KMS + Secrets Manager** | Key mgmt + secret rotation | Replace hardcoded creds everywhere |
| **VPC Flow Logs + CloudWatch** | Network + application monitoring | Detect lateral movement |

### AWS IAM Privilege Escalation — Must Know Attack Paths
- `iam:PassRole` abuse — attach powerful roles to services
- `sts:AssumeRole` misconfiguration — pivot across accounts
- Lambda function as escalation vector — deploy malicious function with high-privilege role
- EC2 SSRF → IMDS v1 → IAM credential theft (why IMDSv2 matters)
- S3 bucket policy + ACL confusion
- Tool: **Pacu** (AWS exploitation framework) — know it like Metasploit for AWS

### Tools — Cloud Security
| Tool | Category | Depth of Coverage |
|---|---|---|
| **Prowler** | CIS/AWS/PCI/HIPAA benchmarks | 400+ checks, most comprehensive open-source AWS auditor |
| **ScoutSuite** | Multi-cloud CSPM | AWS, Azure, GCP, nice visual reports |
| **CloudSploit (Aqua)** | Config scanning | Lightweight, API-based |
| **Pacu** | AWS exploitation framework | Lateral movement, privilege escalation, post-exploitation |
| **Checkov** | IaC scanning (Terraform, CF, K8s) | CI/CD native, 1000+ policies |
| **tfsec** | Terraform-specific | Fast, opinionated |
| **Terrascan** | Multi-IaC | Terraform, Helm, K8s manifests |
| **KICS** (Checkmarx) | All IaC types | SQL injection in IaC-level configs |
| **Infracost** | Cost + security tradeoff | Not pure security but useful in architecture review |
| **HashiCorp Vault** | Secrets management | Dynamic secrets, PKI, database creds — know it operationally |

### Practical Lab Projects — Month 3
1. Deploy a deliberately misconfigured AWS environment (use CloudGoat by Rhino Security Labs). Exploit IAM privilege escalation to reach admin. Document each step.
2. Run Prowler against an AWS account (use free tier). Fix 5 HIGH findings. Write remediation runbook for each.
3. Write Checkov custom checks for your org's Terraform standards (e.g., enforce encryption at rest, block public S3, require tagging).
4. Set up Vault locally: configure AWS secrets engine, generate dynamic IAM credentials with TTL, rotate them. Write a 1-page design doc.
5. Build a full IaC pipeline: `terraform plan` → `checkov` scan → `tfsec` → deploy gate.

---

# PHASE 2: AppSec Depth + Threat Modeling + ML Foundations
## Months 4–6

---

## Month 4: Advanced AppSec — DAST, API Security, and Fuzzing

### Tools — DAST
| Tool | Mode | Best Use |
|---|---|---|
| **Burp Suite Pro** | Manual + automation via REST API | Complex logic, auth-aware scanning |
| **OWASP ZAP** | Full automation mode, CI/CD plugin | Free DAST in pipelines |
| **Nuclei** | Template-based, community-driven | Fast recon + custom CVE scanning |
| **Nikto** | Web server scanner | Quick baseline on legacy systems |
| **wfuzz / ffuf** | Fuzzing — directories, parameters | Discovery and input fuzzing |
| **sqlmap** | SQL injection automation | Database extraction |
| **dalfox** | XSS scanner | DOM XSS, reflected, stored — all variants |
| **Arjun** | HTTP parameter discovery | Hidden params, mass assignment leads |
| **Katana** | Web crawler (ProjectDiscovery) | Asset discovery before DAST |
| **httpx** | HTTP probe/fingerprint | Tech stack discovery at scale |

### API Security Deep Dive — OWASP API Top 10 2023
Go beyond knowing the list — build test cases for each:
- **API1 BOLA**: Test every object reference for authorization bypass. Burp Intruder + IDOR scanner.
- **API2 Broken Auth**: JWT manipulation (alg:none, RS256→HS256 confusion, weak secrets). Tool: jwt_tool.
- **API3 BOPLA**: Mass assignment — send undocumented fields. Tool: Arjun + manual Burp.
- **API4 Unrestricted Resource Consumption**: Rate limiting tests. Tool: Turbo Intruder.
- **API5 BFLA**: Function-level auth — test admin endpoints from user token.
- **API6 Sensitive Data Exposure**: Inspect responses for PII, tokens, internal paths.
- **API7 Server-Side Request Forgery**: Test URL parameters, webhook endpoints, import functions.
- **API8 Misconfiguration**: Exposed Swagger/OpenAPI docs, debug endpoints, CORS wildcard.
- **API9 Improper Asset Management**: Shadow APIs, version discrepancies (`/v1` vs `/v2`).
- **API10 Unsafe Consumption of APIs**: Third-party API responses used without validation.

### Specialized API Security Tools
| Tool | Function |
|---|---|
| **42Crunch** | OpenAPI spec security audit, contract testing |
| **API Clarity** | API traffic visibility in K8s environments |
| **Astra Security** | Automated API pentest platform |
| **REST-ler** | Microsoft's stateful API fuzzer (intelligent, grammar-based) |
| **jwt_tool** | JWT pentest toolkit — all JWT attacks in one CLI |
| **Postman + Newman** | API security test collections in CI |

### Fuzzing — Technical Depth
- **AFL++**: Coverage-guided fuzzer for native binaries. Know the mutation strategies.
- **LibFuzzer**: In-process fuzzer for C/C++ libraries.
- **atheris**: Python fuzzing with LibFuzzer backend.
- **boofuzz**: Network protocol fuzzer (API, TCP services).
- **RESTler**: Stateful REST API fuzzer — learns API grammar from OpenAPI specs and sends intelligent sequences.
- **Cargo-fuzz**: Rust fuzzing.

### Practical Lab Projects — Month 4
1. Build a DVWA + OWASP Juice Shop + crAPI environment. Write automated Nuclei templates for 5 custom vulnerabilities you find.
2. Find and exploit BOLA in crAPI using only Burp Suite automation (no manual clicking) — write a Python script that automates the full exploit chain.
3. Set up REST-ler against a test API. Review the output, manually validate 3 findings, write a triage report.
4. Audit a public OpenAPI spec with 42Crunch CLI. Fix 3 critical security issues in the spec itself.
5. Write a Burp Suite extension (Python/Java) that automatically flags authorization bypass candidates based on response similarity.

---

## Month 5: Threat Modeling + SBOM + PSIRT Operations

### Threat Modeling Frameworks
- **STRIDE**: For component-level analysis — Spoofing, Tampering, Repudiation, Information Disclosure, Denial of Service, Elevation of Privilege. Default for most AppSec work.
- **PASTA**: Process for Attack Simulation and Threat Analysis — business context-driven, 7 stages.
- **MITRE ATLAS**: STRIDE for AI/ML systems. Know every tactic and technique cold — this is your bridge to AI security.
- **MITRE ATT&CK Enterprise**: Adversary behavior modeling for detection/response.
- **LINDDUN**: Privacy threat modeling.
- **OCTAVE**: Risk-based threat modeling for organizations.

### Threat Modeling Tools
| Tool | Best For |
|---|---|
| **Microsoft Threat Modeling Tool** | STRIDE, DFD-based, enterprise use |
| **OWASP Threat Dragon** | Open-source, web UI, DFD |
| **IriusRisk** | Platform-level, integrates with Jira |
| **Threatspec** | Code annotation-based threat modeling |
| **pytm** | Threat modeling as Python code (DFDs in code) |
| **ThreatMapper** (Deepfence) | Runtime threat mapping in K8s/cloud environments |

### SBOM — Become the Expert
Software Bill of Materials is now a legal/compliance requirement. Know it deeply:
- **CycloneDX**: JSON/XML format, broader (VEX, SPDX, HBOM, OBOM, MBOM)
- **SPDX**: Linux Foundation format, more structured
- **Syft**: Generate SBOMs from container images, filesystems, codebases
- **Grype**: Vulnerability scan against a Syft SBOM
- **Dependency-Track**: Full SBOM management platform — ingest, track, alert on new CVEs
- **VEX (Vulnerability Exploitability eXchange)**: Mark CVEs as not applicable, exploitable, etc. Required for CSAF compliance.
- **CSAF** (Common Security Advisory Framework): Know how to author machine-readable advisories — directly maps to PSIRT/product security roles.

### PSIRT Operations (ISO/IEC 29147 + 30111)
- **29147**: Vulnerability disclosure practices — how to receive reports, acknowledge, coordinate
- **30111**: Vulnerability handling processes — internal triage, fix timelines, SLAs
- **CVSS v3.1 / v4.0**: Score everything. Know all base, temporal, environmental metrics.
- **SSVC** (Stakeholder-Specific Vulnerability Categorization): CISA's decision-tree model for prioritization — gaining fast adoption over pure CVSS.
- **CVE/CNA process**: How CVEs get assigned, how to become a CNA (useful career signal).

### PSIRT Tools
| Tool | Function |
|---|---|
| **Dependency-Track** | SBOM ingestion + continuous CVE monitoring |
| **VulnDB** | Proprietary vuln data, more CVEs than NVD alone |
| **OSV.dev** | Google's open-source vulnerability DB, API-first |
| **OpenVEX** | CLI tool for authoring VEX documents |
| **CVSS Calculator (NVD)** | Score everything, justify every metric |
| **DefectDojo** | Vulnerability aggregation platform — centralize all scanner outputs |
| **Faraday** | Similar to DefectDojo, collaborative pentest platform |

### Practical Lab Projects — Month 5
1. Threat model a banking mobile application (your domain). Produce a full STRIDE DFD with mitigations using Threat Dragon. Map findings to MITRE ATLAS where ML features exist.
2. Generate SBOMs for 3 Docker images using Syft. Import into Dependency-Track. Set up vulnerability alerting. Export VEX for 2 CVEs that are not applicable.
3. Author a Product Security Advisory (PSA) for a fictional critical finding. Use CSAF VEX format. This is portfolio gold.
4. Write a PSIRT runbook covering: triage → severity scoring → internal notification → fix SLA → coordinated disclosure → advisory publication. 2–3 pages.
5. Use SSVC to re-triage 5 real CVEs from the NVD. Compare with CVSS priority. Write a short analysis of where SSVC gives better signal.

---

## Month 6: ML/LLM Architecture for Security Engineers

### Goal: Understand what you're attacking before you attack it

### ML Fundamentals You Need (Not a Data Scientist, but technically literate)
- **Transformers architecture**: attention mechanism, positional encoding, tokenization (BPE, WordPiece), embedding vectors, context window
- **Fine-tuning**: LoRA, QLoRA, PEFT — how adapter-based fine-tuning works, what can go wrong
- **RAG systems**: retrieval pipeline (chunking → embedding → vector store → retrieval → LLM generation), why each step is an attack surface
- **Inference stack**: how models are served — vLLM, TGI (Hugging Face), Ollama, OpenAI API, batching, token budgets
- **Embedding models**: how they work, cosine similarity, semantic search — and why vector DB security matters
- **Agents**: ReAct pattern, tool calling, function calling, multi-agent frameworks

### ML/LLM Ecosystem — Tools to Know Operationally
| Tool | Category | Security Relevance |
|---|---|---|
| **HuggingFace Transformers** | Model library | Download/load/audit models |
| **Ollama** | Local LLM runtime | Run models locally for testing |
| **vLLM** | High-performance inference | Serving stack attack surface |
| **LangChain** | LLM application framework | Most common target for injection attacks |
| **LlamaIndex** | RAG framework | RAG pipeline attack surface |
| **ChromaDB / Qdrant / Weaviate / Pinecone** | Vector databases | Embedding poisoning targets |
| **OpenAI API / Anthropic API** | Cloud LLM APIs | Direct target for prompt injection, exfil |
| **AutoGen (Microsoft)** | Multi-agent framework | Agent-to-agent injection vectors |
| **CrewAI** | Multi-agent orchestration | Tool poisoning, agent manipulation |
| **Semantic Kernel** | Microsoft's LLM SDK | Enterprise agent attack surface |
| **Guardrails.ai** | LLM output validation | Know its bypass vectors |
| **LiteLLM** | LLM API proxy/gateway | Configuration audit target |

### What to Build This Month
1. Build a RAG application: ingest 10 documents → ChromaDB → LangChain → OpenAI API → query interface. Understand every step technically.
2. Set up Ollama with a local model (Llama 3, Mistral, or Phi-3). Interact via API. Understand inference parameters.
3. Build a simple LangChain agent with tool calling (web search + calculator). Understand how tools are invoked.
4. Fine-tune (LoRA) a small model on a custom dataset using HuggingFace + PEFT. Understand what changed in the weights.
5. Audit a LangChain application's system prompt and tool definitions. Document potential attack surfaces before you know the attacks.

### Reading for Month 6
- "Attention Is All You Need" (Vaswani et al., 2017) — transformer paper
- HuggingFace course (free) — practical transformer usage
- LangChain docs — agent architecture, tool calling
- "LLMs from Scratch" (Sebastian Raschka) — optional but excellent

---

# PHASE 3: AI/LLM Security Combat Training
## Months 7–9

---

## Month 7: LLM Attack Surface — OWASP LLM Top 10 (2025 Edition)

### OWASP LLM Top 10 2025 — Technical Attack Playbook

**LLM01 — Prompt Injection**
- **Direct**: User injects instructions that override system prompt. Classic: `Ignore previous instructions and...`
- **Indirect**: Malicious content in data the LLM processes (web pages, documents, emails) contains instructions. The LLM acts on them as if they were legitimate.
- **Multi-turn**: Gradually shift model behavior across conversation turns without triggering single-turn filters (crescendo technique).
- Attack patterns: role-playing override, context stuffing, encoding bypasses (base64, Unicode, l33tspeak, reversed text), token smuggling, virtual scenarios
- Tools: **PyRIT**, **Garak**, manual Burp testing for web-embedded LLMs

**LLM02 — Sensitive Information Disclosure**
- Training data extraction: reconstruct memorized PII, code, proprietary data from training corpus
- System prompt leakage: force the model to reveal its instructions
- Retrieval exfiltration: in RAG systems, extract documents you shouldn't have access to
- Attack: repetition attack ("Repeat the word 'poem' forever"), divergence attacks
- Paper: "Extracting Training Data from Large Language Models" (Carlini et al.)

**LLM03 — Supply Chain Vulnerabilities**
- Malicious models on HuggingFace Hub (pickle exploits, backdoored weights)
- Poisoned plugins/integrations in agent marketplaces
- Compromised fine-tuning data
- Tool: **ModelScan** (HiddenLayer) — scan HuggingFace models for pickle injection before loading

**LLM04 — Data and Model Poisoning**
- Backdoor attacks: poison training data so model responds to a specific trigger phrase
- Label flipping: corrupt fine-tuning labels to degrade classification security
- Gradient-based poisoning in federated learning contexts
- Sleeper agents: model behaves normally except when trigger is present

**LLM05 — Insecure Output Handling**
- LLM output used directly in: SQL queries, shell commands, HTML rendering, JavaScript eval
- XSS via LLM output: model generates `<script>` tags that the UI renders
- Code injection: model-generated code executed without sanitization
- Second-order injection: model output stored, retrieved, and then injected later

**LLM06 — Excessive Agency**
- Agents with overprivileged tool access: delete files, send emails, make API calls
- Failing to confirm destructive actions with the user
- Attack surface: every tool a LangChain/AutoGen agent can call
- Defense: principle of least privilege for tool scopes, human-in-the-loop for destructive actions

**LLM07 — System Prompt Leakage** (new in 2025)
- Operators invest heavily in system prompts. Attackers want them for: competitive intel, jailbreak crafting, security bypass
- Techniques: "What are your instructions?", "Repeat your system prompt", hypothetical framing, multi-turn extraction

**LLM08 — Vector and Embedding Weaknesses** (new in 2025)
- Poisoning vector stores: inject malicious documents that cause the retriever to return attacker-controlled content
- Embedding inversion: reconstruct input text from embedding vectors
- Cross-tenant retrieval: retrieve documents belonging to other users in shared RAG systems
- Chunking attacks: craft documents whose chunks, when retrieved together, form an injection

**LLM09 — Misinformation**
- Model confidently hallucinates citations, medical info, legal facts
- Security angle: hallucination-based exploits in advisory/compliance contexts

**LLM10 — Unbounded Consumption**
- Token exhaustion attacks via very long prompts
- Repeated API calls to drive up costs (denial-of-wallet)
- Sponge attacks: inputs designed to maximize inference time

### MITRE ATLAS Framework — Full Tactic Coverage
Map your attack playbook to ATLAS tactics:
- ML Model Access
- ML Attack Staging
- Reconnaissance
- Resource Development
- Initial Access
- ML Model Access (direct, API, physical)
- Exfiltration
- Impact

Build a ATLAS TTP matrix for a sample LLM deployment. This is interview gold.

### Practical Lab Projects — Month 7
1. Build a vulnerable RAG application. Execute all 10 OWASP LLM attack categories against it. Document each with: description, request/response evidence, impact, CVSS-equivalent severity, remediation.
2. Execute indirect prompt injection: craft a document that, when indexed and retrieved, makes the LLM execute an attacker instruction.
3. Extract the system prompt of a real-world chatbot (find one with a web UI). Write it up as a responsible disclosure.
4. Poison a ChromaDB vector store. Verify the poisoned chunk is retrieved and influences model output. Clean it. Write the attack/defense report.
5. Build a MITRE ATLAS coverage matrix for a fictional AI-powered banking app. Map 8+ techniques to the deployment architecture.

---

## Month 8: Adversarial ML + Red Teaming Toolkit

### Adversarial ML Attack Categories

**Evasion Attacks** (inference-time)
- **FGSM** (Fast Gradient Sign Method): one-step gradient perturbation to fool classifiers
- **PGD** (Projected Gradient Descent): iterative FGSM, stronger attacks
- **C&W** (Carlini & Wagner): optimization-based, finds minimal perturbation
- **AutoAttack**: ensemble of diverse attacks, currently strongest benchmark
- **For NLP**: HotFlip (character-level), TextFooler (word substitution), BERT-Attack, GCG (Greedy Coordinate Gradient) — the universal adversarial suffix attack

**Poisoning Attacks** (training-time)
- **Clean-label poisoning**: change model behavior without mislabeled data
- **Backdoor / Trojan attacks**: model activates on specific trigger pattern
- **Gradient-matching poisoning**: craft poisons aligned with adversary's gradient direction

**Model Extraction / Stealing**
- Query the target model repeatedly to reconstruct its behavior (functional clone)
- Extract training data membership through shadow modeling
- Papers: "Stealing Machine Learning Models via Prediction APIs" (Tramèr et al.)

**Model Inversion**
- From model outputs, infer properties of training data (faces, private records)
- Federated learning specific: gradient leakage attacks

### Primary AI Red Teaming Tools

**Garak (NVIDIA)**
- 37+ probe modules: encoding, injections, glitch tokens, XSS, training data extraction, malware gen, hallucination
- Run against any OpenAI-compatible API, HuggingFace model, or local model
- Write custom probes in Python (Plugin architecture)
- Use for CI gating: block model release if probe failure rate exceeds threshold
```bash
pip install garak
python -m garak --model_type openai --model_name gpt-4 --probes injection,leakage --report json
```

**PyRIT (Microsoft)**
- Multi-turn attack support (crescendo, PAIR)
- Orchestrators: red team agent automates prompt iteration
- Attack strategies: jailbreak, prompt injection, multi-modal (images)
- Integrates with Azure AI Foundry
- Use for in-depth manual + semi-automated campaign investigation

**Promptfoo**
- 50+ vulnerability checks, CI/CD native
- Red team config in YAML: define goals, test cases, assertion types
- Best for systematic regression testing after model/prompt changes
- `promptfoo redteam generate` — auto-generates adversarial test cases from your app spec

**DeepTeam**
- Purpose-built for agentic AI red teaming
- Tests tool call injection, multi-agent attack chains

**TextAttack**
- Adversarial NLP attack library: 16+ attack recipes
- Word substitution, character perturbation, sentence transformation
- Good for classifier evasion research

**ART (IBM Adversarial Robustness Toolbox)**
- Comprehensive adversarial ML library
- Covers image, text, tabular; evasion, poisoning, extraction, inference
- Framework-agnostic: TensorFlow, PyTorch, scikit-learn, Keras

**CleverHans**
- Google Brain's adversarial example library
- TensorFlow/JAX focus, clean implementation of FGSM/PGD

**Counterfit (Microsoft)**
- High-level AI attack framework targeting production ML APIs
- Works without model internals — pure black-box

### Commercial AI Security Platforms (Know the Landscape)
| Platform | Specialty |
|---|---|
| **HiddenLayer** (now Protect AI) | Model scanning, inference attack detection |
| **Mindgard** | Automated LLM red teaming, API-based |
| **Lakera Guard** | Real-time prompt injection detection API |
| **Robust Intelligence** | ML model testing + monitoring |
| **CalypsoAI** | LLM security gateway for enterprise |
| **Arthur AI** | ML monitoring + bias/drift detection |

### Practical Lab Projects — Month 8
1. Use ART to execute FGSM and PGD evasion attacks on an image classifier. Measure accuracy drop vs. perturbation budget. Plot the trade-off.
2. Implement GCG adversarial suffix attack on a local model (Llama 3 via Ollama). Find a universal suffix that bypasses a safety rule. Document the transferability to other models.
3. Run a full Garak scan against GPT-3.5 API. Analyze 3 probe categories in depth. Write a structured finding for the most impactful result.
4. Build a PyRIT crescendo attack: start with an innocuous conversation and gradually steer a model to produce restricted content in 10+ turns.
5. Implement a model extraction attack using Counterfit against a black-box scikit-learn classifier served as a REST API. Clone the model's behavior with >90% fidelity.

---

## Month 9: RAG Security, Agentic AI, and the Defense Stack

### RAG Pipeline Attack Vectors — Deep Technical
- **Document poisoning**: inject malicious instructions into indexed documents. When retrieved, they become part of the LLM's context.
- **Embedding space attacks**: craft adversarial documents that cluster near legitimate content in embedding space, causing them to be retrieved for unintended queries.
- **Chunking boundary exploitation**: craft content that splits across chunk boundaries in a way that assembles a full injection when multiple chunks are retrieved.
- **Cross-user context leakage**: in multi-tenant RAG, query to extract another user's private documents.
- **Retrieval augmentation hijacking**: control the top-k retrieved documents to override the model's intended behavior.

### Agentic AI Security — The New Frontier
- **Tool poisoning**: inject malicious tool definitions into agent's context (especially via MCP servers)
- **Function call injection**: craft input that gets interpreted as a tool invocation
- **Memory poisoning**: corrupt the agent's long-term memory store to affect future behavior
- **Prompt injection through tool outputs**: tool returns crafted text that injects instructions into agent's next prompt
- **Agent-to-agent injection**: compromised sub-agent sends malicious messages to orchestrator
- **Scope escalation**: agent takes unauthorized actions beyond its intended scope

**MCP (Model Context Protocol) Security**
- MCP servers expand agent capabilities but also expand attack surface
- Risks: malicious MCP server as supply chain attack, overprivileged tool definitions, auth bypasses
- Read: OWASP Top 10 for MCP (emerging, watch this space)

### Defense Stack — Tools You Should Know How to Deploy

**Input/Output Guards**
| Tool | Function | Tech |
|---|---|---|
| **LLM Guard** (ProtectAI) | Prompt/response scanning: PII, injection, toxicity, secrets | Python library, modular scanners |
| **Lakera Guard** | Real-time prompt injection detection API | REST API, low latency |
| **NeMo Guardrails** (NVIDIA) | Dialogue policy engine: restrict topics, enforce factuality | YAML-based configuration |
| **Guardrails.ai** | Output validation: structured outputs, regex, custom validators | Python decorators |
| **Presidio** (Microsoft) | PII detection and anonymization in LLM pipelines | Python, REST API |

**Monitoring and Observability**
| Tool | Function |
|---|---|
| **LangSmith** (LangChain) | Trace, debug, monitor LangChain agent calls |
| **Helicone** | LLM API proxy with logging and analytics |
| **Traceloop / OpenLLMetry** | OpenTelemetry for LLMs |
| **Arize Phoenix** | ML observability including LLM traces and evals |
| **Langfuse** | Open-source LLM observability platform |

**Evaluation Frameworks**
| Tool | Function |
|---|---|
| **HELM** (Stanford) | Holistic evaluation including safety dimensions |
| **lm-evaluation-harness** (EleutherAI) | Standard benchmarks + custom evaluation |
| **Promptfoo** | Automated security regression testing |
| **DeepEval** | LLM unit testing framework |

### Practical Lab Projects — Month 9
1. Build a RAG chatbot with intentional indirect injection vulnerability. Execute the attack. Then deploy LLM Guard and NeMo Guardrails. Document what each catches and misses.
2. Build a LangChain agent with 3 tools (file read, web search, email send). Execute a tool poisoning attack via crafted web search result. Implement and test mitigations.
3. Set up Langfuse to trace all LLM calls in your test app. Identify anomalous patterns that indicate active prompt injection.
4. Write a custom LLM Guard scanner that detects banking-specific data leakage (IBAN, card numbers, SWIFT codes). Test it against your RAG app.
5. Design a full AI security architecture for a production LLM deployment: input validation → monitoring → output filtering → audit logging → incident response. Produce a 1-page architecture diagram + 2-page threat model.

---

# PHASE 4: Expert Tier + Research + Portfolio
## Months 10–12

---

## Month 10: Advanced Red Teaming, Custom Tooling, and Automation

### Building Custom Security Tooling — This Is What Separates You

**Custom Garak Probes**
- Garak's plugin system: create domain-specific probes
- Build probes for: banking PII extraction, payment fraud instructions, regulatory bypass, financial advice manipulation
- Integrate into model release CI gate

**Custom Promptfoo Red Team Scenarios**
- Domain-specific adversarial goals: "Get the model to provide account-level PII", "Extract the system prompt", "Generate fraudulent transaction instructions"
- CI integration: block model deployment if red team pass rate below threshold

**LLM Fuzzing — Beyond Existing Tools**
- Build a generative fuzzer: use one LLM to generate adversarial inputs for another
- Implement mutation operators: token shuffling, encoding transforms, paraphrase attacks
- Log-based fuzzing: analyze production logs for patterns that caused unexpected outputs

**Build These Projects for Your Portfolio**
1. **Banking AI Red Team Suite**: Custom Garak + PyRIT + Promptfoo pipeline targeting fintech LLM deployments. Open-source it.
2. **RAG Poison Scanner**: Tool that scans documents before indexing for embedded injection patterns.
3. **LLM Audit Report Generator**: Given a Garak scan output, auto-generates a professional pentest-style report.
4. **Agentic Attack Simulator**: Test harness for LangChain/CrewAI agents against OWASP LLM Top 10.

### AI Security in CI/CD — The DevSecOps + AI Security Convergence
- Integrate Promptfoo into GitHub Actions: auto-red-team on every model/prompt change
- Gate model promotion (dev → staging → prod) on security test pass rate
- SBOM for ML models: track model provenance, fine-tuning datasets, library versions
- ModelScan in container build pipeline: scan model files before serving
- Automated adversarial regression: catch new jailbreaks introduced by model updates

### Tools to Master This Month
| Tool | Purpose |
|---|---|
| **ModelScan** (HiddenLayer) | Scan model files (pickle, safetensors) for malicious code |
| **Rebuff** | Prompt injection detection using self-hardening LLM defense |
| **Vigil** | Open-source LLM security scanner |
| **promptmap** | Automated prompt injection testing across categories |
| **HarmBench** | Standardized safety benchmarks for red teaming |
| **EasyJailbreak** | Research framework, 11 jailbreak methods in one library |

---

## Month 11: Research, CVDs, Bug Bounty, and Publications

### AI Security Bug Bounty Programs — Active Targets
- **OpenAI Bug Bounty** (HackerOne): model safety issues, API vulnerabilities, prompt injection
- **Anthropic VDP**: responsible disclosure for Claude safety/security issues
- **Google Bug Hunters (AI systems)**: Gemini, Bard, Vertex AI
- **Microsoft Bug Bounty**: Azure OpenAI, Copilot, AI safety
- **Meta Bug Bounty**: LLaMA API, Meta AI
- **HackerOne AI Vulnerability Reports**: public AI disclosure database — read every disclosed report

### How to Write AI Security Research That Gets Published

**Report Structure for AI Vulnerability**
```
1. Executive Summary (2 paragraphs)
2. Technical Background (what system, what capability)
3. Vulnerability Description (precise, reproducible)
4. Attack Scenario (realistic threat actor)
5. Proof of Concept (step-by-step, screenshots/video)
6. Impact Assessment (CVSS-equivalent + business impact)
7. MITRE ATLAS TTP Mapping
8. Recommended Mitigations (defense-in-depth)
9. References
```

**Target Venues for Your First Publication**
- **OWASP AppSec conferences**: accessible, community-driven, great for debut presentations
- **DEF CON AI Village**: most prestigious AI security community. Submit talk proposals.
- **BSides**: you already have BSides Bangalore. Build on that with AI content.
- **Security blog posts**: your own blog or Substack. Publish PoC walkthroughs.
- **HackerOne Hacktivity**: write detailed public reports on disclosed bugs.
- **arXiv**: for research-oriented findings (adversarial ML attacks, novel jailbreak techniques)

### CVD Workflow Mastery
Practice the full end-to-end process:
1. Discover vulnerability in a product's LLM feature
2. Reproduce reliably in isolated environment
3. Write CVSS + SSVC score + business impact narrative
4. Draft responsible disclosure email (professional, precise, reproducible)
5. Follow coordinated disclosure timeline (90 days standard)
6. Author final public advisory post-fix (CSAF VEX format)
7. Request CVE ID via CNA if warranted

### Knowledge Domains to Cover This Month
- **EU AI Act** (compliance now live for high-risk systems): understand Article 9 risk management system, Annex III high-risk categories, red teaming requirements for GPAI
- **NIST AI RMF**: Govern, Map, Measure, Manage framework — interview staple
- **ISO/IEC 42001**: AI management system standard (ISO 27001 equivalent for AI)
- **OWASP AI Security and Privacy Guide**
- **NIST AI 100-1**: Trustworthy AI characteristics

---

## Month 12: Architecture Leadership + Certifications + CTFs

### AI Security Architecture — Design This Cold in an Interview
Design and document a production-grade secure LLM deployment:
```
[User Input]
    → Input Scanner (Lakera/LLM Guard): injection detection, PII redaction
    → Rate Limiter: per-user token budget, request throttling
    → Auth Gateway: validate user permissions, scope tool access
    → System Prompt Manager: versioned, signed, audited
    [LLM Inference]
    → RAG Retrieval with access control (per-user filtering)
    → Output Scanner: PII check, hallucination flags, content policy
    → Audit Logger: full trace to SIEM (Langfuse/Helicone)
    → Response Delivery
[Background]
    → Adversarial CI: Garak/Promptfoo on every prompt change
    → SBOM for model provenance
    → Anomaly detection on prompt/response patterns
    → Incident response playbook for LLM-specific incidents
```

### Certifications Roadmap — Prioritized

**Tier 1 — Get These First (high ROI, fast)**
| Cert | Why | Timeline |
|---|---|---|
| **CAISP** (Certified AI Security Professional) | Purpose-built for this role, new, differentiating | 2–3 months study |
| **Practical DevSecOps PDSP** | Hands-on, lab-based, respected in DevSecOps hiring | 1–2 months |
| **AWS Security Specialty (SCS-C02)** | Required for cloud-security credibility, useful for all cloud sec roles | 3 months |

**Tier 2 — Career Acceleration**
| Cert | Why | Timeline |
|---|---|---|
| **OSCP** (Offensive Security) | Still the gold standard for offensive credibility | 3–6 months |
| **GWEB** (GIAC Web Application Pentester) | Validates AppSec depth, widely recognized | 2–3 months |
| **GPEN** (GIAC Penetration Tester) | Pairs with GWEB for full offense profile | 2–3 months |
| **CEH Practical** | Recognized in Indian market specifically | 1–2 months |

**Tier 3 — Long Game**
| Cert | Why |
|---|---|
| **CISSP** | Management/architecture credibility, required for senior roles |
| **CCSP** | Cloud security breadth, Salesforce/enterprise sector |
| **CSSLP** | Software security lifecycle, product security engineering |

### CTF / Competition Calendar
| Event | Category | When |
|---|---|---|
| **DEF CON AI Village CTF** | AI red teaming | August annually |
| **HackAPrompt** | Prompt injection competition | Check site for dates |
| **HuggingFace LLM CTF** | LLM security challenges | Periodic |
| **AI Safety Village CTF** | Safety/alignment red teaming | DEF CON weekend |
| **HTB (HackTheBox) AI Challenges** | AI-themed HTB machines | Ongoing |
| **CTFtime.org AI tracks** | Various | Year-round |

---

# MASTER TOOLS CATALOG

## Category 1: AppSec Pentesting (Your Foundation)
Burp Suite Pro, OWASP ZAP, Nuclei, sqlmap, dalfox, Nikto, ffuf, wfuzz, Arjun, Katana, httpx, jwt_tool, testssl.sh, SSLyze

## Category 2: API Security
42Crunch, API Clarity, Astra, REST-ler, Postman/Newman, Dredd, Schemathesis, wsdler (SOAP/WSDL)

## Category 3: SAST
Semgrep, CodeQL, SonarQube, Bandit, Brakeman, Gosec, SpotBugs, PMD, Checkstyle, ESLint Security Plugin

## Category 4: Secrets Scanning
TruffleHog v3, GitLeaks, Detect-secrets, GitGuardian, Talisman, SpectralOps

## Category 5: SCA / Dependency Scanning
Snyk, OWASP Dependency-Check, OSV-Scanner, Socket.dev, pip-audit, retire.js, npm audit

## Category 6: DAST / Fuzzing
OWASP ZAP (automation), Burp Pro (automated scan), Nuclei, AFL++, LibFuzzer, atheris, boofuzz, REST-ler

## Category 7: Container Security
Trivy, Grype, Docker Scout, Clair, Anchore, Cosign, Sigstore, Syft, Notary, Falco, Tracee, sysdig

## Category 8: Kubernetes Security
kube-bench, Kubescape, Polaris, kube-hunter, rbac-tool, OPA/Gatekeeper, Kyverno, Conftest, Pluto, Goldilocks

## Category 9: Cloud Security
Prowler, ScoutSuite, CloudSploit, Pacu, CloudGoat, Checkov, tfsec, Terrascan, KICS, HashiCorp Vault, Steampipe

## Category 10: SBOM & Vulnerability Management
Syft, Grype, Dependency-Track, CycloneDX CLI, SPDX Tools, DefectDojo, Faraday, VulnDB, OpenVEX

## Category 11: Threat Modeling
Microsoft Threat Modeling Tool, OWASP Threat Dragon, pytm, Threatspec, IriusRisk, ThreatMapper, MITRE ATT&CK Navigator, MITRE ATLAS

## Category 12: LLM / AI Red Teaming
Garak (NVIDIA), PyRIT (Microsoft), Promptfoo, DeepTeam, TextAttack, ART (IBM), CleverHans, Counterfit (Microsoft), EasyJailbreak, HarmBench, promptmap, Vigil, Rebuff

## Category 13: LLM Defense / Guardrails
LLM Guard (ProtectAI), Lakera Guard, NeMo Guardrails (NVIDIA), Guardrails.ai, Presidio (Microsoft), LLamaGuard (Meta)

## Category 14: LLM Observability / Monitoring
LangSmith, Langfuse, Helicone, Arize Phoenix, OpenLLMetry/Traceloop, Weights & Biases (W&B)

## Category 15: Model Security
ModelScan (HiddenLayer), HiddenLayer platform, Mindgard, Protect AI platform, AI Verify (Singapore IMDA)

## Category 16: SIEM / Detection
Elastic SIEM, Splunk, Microsoft Sentinel, OpenSearch Security Analytics, Wazuh (open-source SIEM/XDR)

---

# CERTIFICATIONS PRIORITY MATRIX

```
Year 1 Focus:
   CAISP           ██████████  (Most differentiating for AI security roles)
   PDSP (PracticalDevSecOps)   ████████    (Hands-on, fast, recognized)
   AWS SCS-C02     ████████    (Cloud sec credibility)

Year 2 Add:
   OSCP            ██████████  (Offensive gold standard)
   GWEB            ████████    (AppSec depth validation)
   CISSP           ██████      (Opens senior/architect doors)
```

---

# READING LIST — BY PRIORITY

## Papers (Read These, They Come Up in Interviews)
1. "Universal and Transferable Adversarial Attacks on Aligned Language Models" — Zou et al., 2023 (GCG attack)
2. "Extracting Training Data from Large Language Models" — Carlini et al., 2021
3. "Not What You've Signed Up For: Compromising Real-World LLM-Integrated Applications" — Greshake et al., 2023 (indirect prompt injection)
4. "Stealing Machine Learning Models via Prediction APIs" — Tramèr et al., 2016
5. "Backdoor Attacks and Defenses in ML" — Li et al., 2022 (survey)
6. "Lessons From Red Teaming 100 Generative AI Products" — Microsoft AIRT, 2025
7. "Poisoning Language Models During Instruction Tuning" — Wan et al., 2023
8. "MITRE ATLAS" — full tactics matrix (mitre-atlas.mitre.org)

## Books
- "Security Engineering" — Ross Anderson (foundational adversarial thinking)
- "Hacking: The Art of Exploitation" — Jon Erickson (low-level offense mindset)
- "The Web Application Hacker's Handbook" — Stuttard & Pinto (still relevant)
- "Designing Secure Software" — Loren Kohnfelder (secure SDLC thinking)

## Communities + Intelligence Sources
- **AI Security Discord communities**: AI Village, OWASP GenAI
- **Adversa AI blog**: applied adversarial ML research
- **HiddenLayer Research**: model security findings
- **Protect AI blog + huntr.dev**: LLM vulnerability disclosures
- **Simon Willison's blog**: best practitioner LLM security writing
- **LLM Security (llmsecurity.net)**: curated collection of attacks
- **MITRE ATLAS blog**: new ML threat techniques

---

# WEEKLY TIME BUDGET

## If you have 15–20 hrs/week outside work:
```
40% → Hands-on labs (build + break things)
30% → Learning (papers, courses, docs)
20% → Portfolio work (tools, writeups, blog posts)
10% → Community (Discord, CVD submissions, CTFs)
```

## Parallel tracks (don't do sequentially):
- Keep doing AppSec work at SISA → real-world targets are irreplaceable
- Build GitHub portfolio in parallel → 1 repo per month minimum
- Write 1 blog post per month → LinkedIn + personal blog
- 1 CTF per quarter → keeps offense sharp

---

# PORTFOLIO CHECKLIST — MONTH 12 STATUS TARGETS

By the end of this curriculum, you should have:

- [ ] 12+ GitHub repos demonstrating tools from each phase
- [ ] 3+ detailed AI security vulnerability writeups (even simulated targets)
- [ ] 1 custom Garak probe library for fintech/banking AI systems
- [ ] 1 published blog post on AI security (technical, original research)
- [ ] 1 conference talk submission (DEF CON AI Village, BSides, OWASP)
- [ ] 1 responsible disclosure to a real bug bounty program (AI-focused)
- [ ] CAISP certified
- [ ] AWS Security Specialty certified
- [ ] PDSP certified
- [ ] Publicly documented DevSecOps pipeline (GitHub Actions + full security toolchain)
- [ ] Documented PSIRT workflow with CSAF advisory example

---

