# TRINITY — Competency Dependency Graph

**Version:** 1.0 · **Status:** Initial model for review

This graph is a prerequisite guide, not a rigid school timetable. Arrows mean “normally benefits from / requires prior competence in.” They do not mean that every learner must complete every node before starting any practice.

## 1. Cybersecurity & IT — foundation graph

```mermaid
flowchart TD
    A[Computer Fundamentals] --> B[Operating Systems]
    A --> C[Networking Fundamentals]
    A --> D[Programming Fundamentals]
    B --> E[System Administration]
    C --> F[Network Services and Protocols]
    D --> G[Algorithms and Data Structures]
    D --> H[Python Automation]
    E --> I[System Security]
    F --> J[Network Security]
    G --> K[Software and Web Fundamentals]
    K --> L[Application Security]
    H --> M[Log Parsing and Automation]
    I --> N[Blue Team Operations]
    J --> N
    M --> N
    L --> O[Secure Software Engineering]
    E --> P[Virtualization and Containers]
    P --> Q[Infrastructure and Cloud Foundations]
    Q --> R[Cloud Security]
    O --> S[DevSecOps]
    N --> T[Detection Engineering and Incident Response]
```

### Specialization branches

| Branch | Recommended foundations | Notes |
| --- | --- | --- |
| Blue Team / SOC | Operating systems, networking, logs, security fundamentals | Build triage and investigation skills using lab telemetry. |
| Detection Engineering | Blue-team operations, event formats, scripting, basic statistics | Detection quality requires testing and tuning. |
| DFIR | Operating systems, filesystems, networking, logs, evidence handling | Preserve evidence integrity and document methods. |
| Application Security | Programming, web, HTTP, databases, authentication | Practice on intentionally vulnerable applications and owned code. |
| Penetration Testing | Networking, operating systems, scripting, web, security fundamentals | Only within authorized scope. |
| Cloud Security | Networking, Linux, identity, virtualization, cloud concepts | Learn one cloud platform's fundamentals before comparing providers. |
| DevSecOps | Software engineering, Git, CI/CD, containers, infrastructure | Integrate security checks into delivery workflows. |
| Malware Analysis | OS internals, programming, assembly basics, debugging, safe lab operations | Advanced branch; isolate samples and follow safe handling procedures. |
| Reverse Engineering | C, assembly, computer architecture, debugging | A distinct advanced skill set; not a prerequisite for all security work. |
| Cryptography Engineering | Discrete math, number theory, probability, programming | Use established cryptographic libraries; do not invent production cryptography. |
| GRC / Risk | Security principles, business context, writing, risk analysis | Deep programming is not a universal prerequisite. |
| Threat Intelligence | Networking, security concepts, research, analytical writing | Source evaluation and confidence statements matter. |
| OT / IoT Security | Networking, embedded systems, electronics, safety engineering | Requires domain-specific safety awareness. |
| AI/ML Security | Programming, ML fundamentals, software security, threat modeling | Optional specialization, not part of the required core. |

## 2. General Studies — mathematics and literacy

```mermaid
flowchart TD
    A[Arithmetic and Number Sense] --> B[Algebra and Functions]
    B --> C[Logic, Sets, and Relations]
    B --> D[Geometry and Trigonometry]
    C --> E[Discrete Mathematics]
    E --> F[Combinatorics]
    E --> G[Number Theory]
    G --> H[Modular Arithmetic]
    H --> I[Introductory Cryptography]
    E --> J[Proof and Abstract Reasoning]
    J --> K[Abstract Algebra]
    K --> L[Finite Fields]
    L --> M[Advanced Cryptography Concepts]
    B --> N[Calculus]
    B --> O[Probability and Statistics]
    O --> P[Data Analysis]
    O --> Q[Risk and Anomaly Reasoning]
    N --> R[Broader STEM and Optimization]
```

English reading, writing, and research literacy run alongside all tracks. They support documentation, source evaluation, technical reports, and communication; they are not a gate that must be “completed” before technical learning.

## 3. Drawing & Visual Art

```mermaid
flowchart TD
    A[Observation and Visual Comparison] --> B[Line and Ellipse Control]
    B --> C[2D Shapes]
    C --> D[3D Form Construction]
    D --> E[Perspective and Spatial Reasoning]
    A --> F[Proportion and Measurement]
    D --> G[Light and Value]
    F --> H[Gesture and Figure Proportions]
    H --> I[Simplified Anatomy]
    F --> J[Head Construction]
    J --> K[Facial Features and Expression]
    I --> L[Character Construction]
    K --> L
    E --> M[Environment and Composition]
    G --> N[Rendering and Color]
    L --> O[Character Design and Reference Sheets]
    N --> O
```

## 4. Cross-track projects

| Project | Cyber/IT skills | General-study skills | Visual skills |
| --- | --- | --- | --- |
| Network monitoring dashboard | Networking, Python, logs, visualization | Statistics, data interpretation, technical writing | Layout, hierarchy, chart readability |
| Security incident report | Event analysis, evidence handling | English/Indonesian writing, logic, source evaluation | Diagrams and clear visual communication |
| Cryptography learning notebook | Python, safe library use | Discrete math, number theory, modular arithmetic | Clear diagrams and explanatory figures |
| Character reference sheet | File/version management and asset workflow | Proportion, measurement, structured critique | Anatomy, expression, costume, consistency |

## 5. Competency gate

Use a 0–4 rubric for each competency:
- **0:** not attempted;
- **1:** recognizes terms but cannot explain or perform;
- **2:** performs with substantial guidance;
- **3:** performs independently and explains reasoning;
- **4:** adapts, troubleshoots, and evaluates trade-offs.

A prerequisite is considered sufficiently established for the next module at level 3, unless the module explicitly defines a different gate. Keep evidence links in the learning log.

## 6. Graph maintenance rules

- Add an edge only when a prerequisite relationship is defensible.
- Mark edges as required, recommended, or helpful in the module metadata if the distinction matters.
- Do not create a single giant linear path across unrelated specialties.
- Permit parallel study when the learner has the necessary foundations.
- Revisit the graph after practical projects reveal missing or unnecessary prerequisites.
