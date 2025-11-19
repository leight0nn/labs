# CLAUDE.md - AI Assistant Guide for Docker Labs Repository

> Last Updated: 2025-11-19
> Repository: Docker Tutorials and Labs
> Purpose: Educational Docker tutorials and hands-on labs

## Table of Contents

- [Repository Overview](#repository-overview)
- [Directory Structure](#directory-structure)
- [Tutorial Categories](#tutorial-categories)
- [Common Patterns and Conventions](#common-patterns-and-conventions)
- [Technology Stack](#technology-stack)
- [Development Workflows](#development-workflows)
- [Documentation Standards](#documentation-standards)
- [Git Conventions](#git-conventions)
- [Key Guidelines for AI Assistants](#key-guidelines-for-ai-assistants)
- [Common Tasks Reference](#common-tasks-reference)

---

## Repository Overview

This is an **educational repository** containing Docker tutorials and hands-on labs authored by Docker and community members. The repository prioritizes **clear, accessible documentation** for learners at all levels, from absolute beginners to advanced practitioners.

### Core Characteristics

- **Purpose:** Educational tutorials, not production code
- **Philosophy:** Tutorial-first, automation-second
- **Target Audience:** Docker learners from beginner to advanced
- **Content Type:** Progressive, hands-on labs with sample applications
- **Statistics:** 122+ markdown files, ~13,786 lines of documentation, 26+ Dockerfiles

### Key Principles

1. **Progressive Learning:** Tutorials build from simple concepts to complex topics
2. **Hands-On Focus:** Every tutorial includes practical exercises
3. **Multi-Platform:** Covers Linux and Windows containers
4. **Multi-Language:** Examples in Python, Node.js, Java, and .NET
5. **Community-Driven:** Open to contributions following Apache license

---

## Directory Structure

```
/home/user/labs/
├── .github/              # Issue templates for bug reports
├── .git/                 # Git repository metadata
├── beginner/             # Entry-level Docker tutorials
│   ├── chapters/         # Progressive lessons
│   └── flask-app/        # Sample Python Flask application
├── developer-tools/      # IDE and language-specific guides
│   ├── java/             # Java Docker integration
│   ├── java-debugging/   # Live debugging Java in containers
│   ├── nodejs-debugging/ # Live debugging Node.js in containers
│   └── ruby/             # Ruby guides (minimal)
├── security/             # Docker security features
│   ├── apparmor/         # AppArmor profiles
│   ├── capabilities/     # Linux capabilities
│   ├── trust/            # Docker Content Trust
│   ├── cgroups/          # Control groups
│   ├── seccomp/          # Secure computing mode
│   └── userns/           # User namespaces
├── networking/           # Container networking
│   ├── concepts/         # Networking theory
│   └── A1-A4/            # Progressive networking tutorials
├── swarm-mode/           # Docker Swarm orchestration
│   ├── beginner-tutorial/# Swarm basics with automation scripts
│   └── cloud-quick-start/# Cloud deployment guide
├── windows/              # Windows containers and .NET
│   ├── modernize-traditional-apps/ # ASP.NET modernization (major focus)
│   ├── sql-server/       # SQL Server in containers
│   └── registry/         # Windows container registry
├── 12factor/             # 12-factor app methodology
│   └── 00-12/            # 13 chapters covering all factors
├── dockercon-us-2016/    # DockerCon conference labs
│   ├── docker-developer/ # Developer workflows
│   ├── docker-datacenter/# Enterprise Docker
│   ├── docker-cloud/     # Cloud deployment
│   └── docker-orchestration/ # Native orchestration
├── Docker-Orchestration/ # Advanced orchestration workshop
├── registry/             # Private Docker registry setup
├── slides/               # Presentation materials (.key, .pdf)
├── README.md             # Repository overview and index
├── contribute.md         # Contribution guidelines
└── LICENSE               # Apache 2.0 license
```

### Directory Organization Principles

- **Subject-based:** Top-level directories organized by topic, not technology
- **Progressive depth:** Each directory contains beginner to advanced content
- **Self-contained:** Each tutorial includes all necessary files
- **Standard structure:** README.md at each level serves as index

---

## Tutorial Categories

### 1. Beginner Track (`/beginner/`)

**Purpose:** Introduction to Docker fundamentals
**Target Audience:** Newcomers to Docker
**Key Topics:**
- Docker setup and installation
- Working with Alpine Linux containers
- Building and deploying web applications
- Introduction to Docker Swarm

**Structure:**
```
beginner/
├── readme.md           # Main entry point
├── chapters/
│   ├── setup.md        # Installation and verification
│   ├── alpine.md       # Basic container operations
│   ├── webapps.md      # Deploying web applications
│   └── votingapp.md    # Multi-container applications
└── flask-app/          # Sample Python application
    ├── app.py
    ├── requirements.txt
    └── Dockerfile
```

**Sample Application:** Flask web app (~30 lines, minimal dependencies)

---

### 2. Developer Tools (`/developer-tools/`)

**Purpose:** IDE integration and language-specific Docker workflows
**Target Audience:** Developers using Java, Node.js, or Ruby
**Key Topics:**
- Live debugging applications in containers
- IDE configuration (VS Code, Eclipse, IntelliJ, NetBeans)
- Development workflow optimization
- Container-based development environments

**Supported Languages:**
- **Java:** Eclipse, IntelliJ IDEA, NetBeans integration
- **Node.js:** VS Code debugging setup
- **Ruby:** Basic guides (minimal content)

**Pattern:** Each language has:
- Main README with overview
- IDE-specific guides (e.g., `Eclipse-README.md`, `IntelliJ-README.md`)
- Sample application with Dockerfile
- Spanish translations where available (`README_es.md`)

---

### 3. Security (`/security/`)

**Purpose:** Deep dive into Docker security features
**Target Audience:** Security-conscious developers and operators
**Difficulty:** Advanced
**Time:** 30-45 minutes per lab

**Security Topics:**
1. **AppArmor:** Mandatory Access Control profiles
2. **Capabilities:** Linux kernel capabilities management
3. **Content Trust:** Image signing and verification
4. **Control Groups (cgroups):** Resource limiting
5. **Seccomp:** System call filtering
6. **User Namespaces:** UID/GID remapping

**Format:** Each lab includes:
- Learning objectives
- Prerequisites
- Step-by-step instructions
- Verification commands
- Clean-up procedures

---

### 4. Networking (`/networking/`)

**Purpose:** Container networking design patterns
**Structure:** Progressive tutorials (A1-A4)

**Tutorials:**
- **A1:** Network basics and the `docker network` command
- **A2:** Bridge networking (default mode)
- **A3:** Overlay networking (multi-host)
- **A4:** HTTP Routing Mesh (load balancing)

**Additional Resources:**
- `/concepts/` directory with networking theory
- Diagrams and visualizations

---

### 5. Swarm Mode (`/swarm-mode/`)

**Purpose:** Container orchestration with Docker Swarm
**Key Topics:**
- Swarm initialization and node management
- Service deployment and scaling
- Load balancing and routing mesh
- Rolling updates and rollback

**Automation Scripts:**
- `swarm-node-vbox-setup.sh` - VirtualBox cluster setup
- `swarm-node-vbox-teardown.sh` - Cleanup script
- `swarm-node-hyperv-setup.ps1` - Hyper-V setup (Windows)
- `swarm.sh` - Cloud deployment automation

---

### 6. Windows Containers (`/windows/`)

**Purpose:** Docker on Windows and .NET application containerization
**Target Audience:** .NET developers and Windows administrators
**Platform:** Windows Server 2016+, Windows 10 Professional/Enterprise

**Major Focus Areas:**

#### Modernize Traditional Apps
**Location:** `/windows/modernize-traditional-apps/modernize-aspnet/`

**Versioned Progression:**
- **v1-src → v2-src → v3-src:** Application source evolution
- **v1.0 → v1.1 → v1.2:** Docker implementation progression

**Technologies:**
- ASP.NET WebForms and MVC
- SQL Server in containers
- IIS (Internet Information Services)
- MSBuild containerized builds
- Visual Studio 2015/Community

**Build Pattern:**
```
Dockerfile.builder    # Compilation container
Dockerfile           # Runtime container
build.ps1           # PowerShell build script
```

**Other Topics:**
- SQL Server deployment
- Windows registry setup
- Container basics for Windows

---

### 7. 12 Factor Applications (`/12factor/`)

**Purpose:** Building cloud-native applications following 12-factor methodology
**Structure:** 13 numbered chapters (00-12)
**Sample App:** Progressive CRUD REST API

**Chapters:**
- `00_application.md` - Application overview
- `01_codebase.md` - One codebase tracked in version control
- `02_dependencies.md` - Explicitly declare and isolate dependencies
- `03_configuration.md` - Store config in the environment
- `04_external_services.md` - Treat backing services as attached resources
- `05_build_release_run.md` - Strictly separate build and run stages
- `06_processes.md` - Execute the app as stateless processes
- `07_port_binding.md` - Export services via port binding
- `08_concurrency.md` - Scale out via the process model
- `09_disposability.md` - Maximize robustness with fast startup and graceful shutdown
- `10_dev_prod_parity.md` - Keep development, staging, and production as similar as possible
- `11_logs.md` - Treat logs as event streams
- `12_admin_processes.md` - Run admin/management tasks as one-off processes

---

### 8. DockerCon Labs (`/dockercon-us-2016/`)

**Purpose:** Conference hands-on labs
**Format:** Structured workshops with time estimates

**Available Labs:**
- Docker for Developers
- Docker Datacenter
- Docker Cloud
- Docker Native Orchestration

**Each lab includes:**
- Infrastructure requirements
- Duration estimates (2-4 hours typical)
- Pre-requisites
- Step-by-step exercises

---

## Common Patterns and Conventions

### Tutorial Structure Pattern

All tutorials follow a consistent structure:

```markdown
# Tutorial Title

> **Difficulty**: Beginner | Intermediate | Advanced
> **Time**: Approximately X minutes

## What You Will Learn
- Learning objective 1
- Learning objective 2
- Learning objective 3

## Prerequisites
- Required Docker version
- Required knowledge
- Required tools
- Platform requirements

## Table of Contents
- [Section 1 - Topic](#section-1)
- [Section 2 - Topic](#section-2)
- [Next Steps](#next-steps)

## Section 1 - Topic
Explanation of the concept...

```bash
# Command to run
docker run hello-world
```

**Expected Output:**
```
Output shown here
```

**What happened?**
Explanation of what Docker did behind the scenes...

## Next Steps
Continue to [Next Chapter](link)
```

### File Naming Conventions

| Pattern | Usage | Example |
|---------|-------|---------|
| `README.md` | Index and overview at each directory level | All directories |
| `numbered-topic.md` | Sequential chapters | `01_codebase.md`, `02_dependencies.md` |
| `A#-topic.md` | Alphanumeric progression | `A1-network-basics.md`, `A2-bridge-networking.md` |
| `part-#.md` | Multi-part tutorials | `part-1.md`, `part-2.md` |
| `IDE-README.md` | IDE-specific guides | `Eclipse-README.md`, `IntelliJ-README.md` |
| `README_lang.md` | Translated versions | `README_es.md` (Spanish) |

### Directory Structure Pattern

```
tutorial-name/
├── README.md              # Overview and index
├── images/                # Screenshots and diagrams
│   └── *.png
├── chapters/ or numbered files/  # Tutorial content
│   ├── setup.md
│   ├── chapter1.md
│   └── chapter2.md
├── app/ or example-app/   # Sample application
│   ├── Dockerfile
│   ├── app.{py,js,java}
│   ├── requirements.txt or package.json or pom.xml
│   └── docker-compose.yml (if multi-container)
└── scripts/               # Automation scripts (optional)
    ├── setup.sh
    └── teardown.sh
```

---

## Technology Stack

### Languages and Frameworks

| Language | Frameworks | Sample Apps | Tutorial Location |
|----------|------------|-------------|-------------------|
| **Python** | Flask 0.10.1 | Simple web app, REST API | `/beginner/flask-app/`, `/12factor/` |
| **Node.js** | Express 4.14, Handlebars 3.0 | Debugging demo, web server | `/developer-tools/nodejs-debugging/` |
| **Java** | Spring 3.2, Hibernate 4.1 | Registration app (JPA, MySQL) | `/developer-tools/java-debugging/` |
| **.NET** | ASP.NET WebForms, MVC, IIS | Product Launch app, SQL Server | `/windows/modernize-traditional-apps/` |
| **Ruby** | (Minimal content) | - | `/developer-tools/ruby/` |

### Base Images

```dockerfile
# Linux Base Images
FROM alpine:3.5                    # Lightweight Linux (beginner tutorials)
FROM node:5.11.0-slim             # Node.js runtime
FROM nginx                        # Web server for static sites
FROM mysql:5.1                    # Database (Java tutorials)

# Windows Base Images
FROM microsoft/dotnet:latest      # .NET Core runtime
FROM microsoft/aspnet             # ASP.NET pre-configured
FROM microsoft/windowsservercore  # Full Windows Server
FROM microsoft/mssql-server-windows # SQL Server
FROM microsoft/iis                # IIS web server
```

### Development Tools

- **IDEs:** Visual Studio Code, Eclipse, IntelliJ IDEA, NetBeans, Visual Studio 2015
- **Build Tools:** Maven (Java), npm (Node.js), MSBuild (.NET), pip (Python)
- **Debuggers:** Remote debugging on port 8000 (Java), VS Code Node debugger
- **Version Control:** Git (all tutorials assume Git knowledge)

### Infrastructure Components

- **Databases:** MySQL 5.1, SQL Server 2016
- **Web Servers:** Nginx, Tomcat 7/8, IIS
- **Orchestration:** Docker Swarm Mode
- **Registries:** Docker Hub, Private registries (tutorial covers setup)

---

## Development Workflows

### Local Development Pattern

1. **Clone Repository**
   ```bash
   git clone https://github.com/dockersamples/labs.git
   cd labs
   ```

2. **Navigate to Tutorial**
   ```bash
   cd beginner/  # or any other tutorial directory
   ```

3. **Follow README**
   - Start with `README.md` at tutorial level
   - Follow chapter links in order
   - Execute commands step-by-step

4. **Build Sample Applications**
   ```bash
   cd flask-app/  # or other app directory
   docker build -t app-name .
   docker run -p 8080:5000 app-name
   ```

5. **Clean Up**
   ```bash
   docker stop $(docker ps -q)
   docker rm $(docker ps -aq)
   docker rmi app-name
   ```

### Multi-Container Applications

Many tutorials use `docker-compose.yml`:

```yaml
version: "3"

services:
  web:
    build: ./web
    ports:
      - "8080:8080"
    volumes:
      - ./web:/app  # Live code reloading
    links:
      - db
    environment:
      DB_HOST: db

  db:
    image: mysql:5.1
    environment:
      MYSQL_ROOT_PASSWORD: password
      MYSQL_DATABASE: appdb
```

**Workflow:**
```bash
docker-compose up --build  # Build and start all services
docker-compose logs -f     # Follow logs
docker-compose down        # Stop and remove containers
```

### Windows Development Workflow

**PowerShell Build Pattern:**
```powershell
# Navigate to project
cd windows/modernize-traditional-apps/modernize-aspnet

# Build versioned images
docker build `
  -t dockersamples/modernize-aspnet:1.0 `
  -f v1.0/Dockerfile `
  v1.0

# Run container
docker run -d -p 8080:80 dockersamples/modernize-aspnet:1.0
```

**Multi-Stage .NET Build:**
```dockerfile
# Stage 1: Build
FROM microsoft/dotnet-framework:4.7.2-sdk AS builder
WORKDIR /app
COPY . .
RUN msbuild /p:Configuration=Release

# Stage 2: Runtime
FROM microsoft/aspnet:4.7.2
COPY --from=builder /app/publish /inetpub/wwwroot
```

### Automation Scripts

**VirtualBox Swarm Setup (Linux/macOS):**
```bash
cd swarm-mode/beginner-tutorial/
./swarm-node-vbox-setup.sh    # Creates 3-node cluster
./swarm-node-vbox-teardown.sh # Cleans up
```

**Hyper-V Swarm Setup (Windows):**
```powershell
cd swarm-mode/beginner-tutorial/
.\swarm-node-hyperv-setup.ps1  # Creates cluster on Hyper-V
```

---

## Documentation Standards

### Markdown Conventions

1. **Code Blocks Always Include Language Hints:**
   ```markdown
   ```bash
   docker ps
   ```

   ```python
   print("Hello, Docker!")
   ```

   ```dockerfile
   FROM alpine:3.5
   ```
   ```

2. **Show Expected Output:**
   ```markdown
   ```bash
   docker run hello-world
   ```

   **Expected Output:**
   ```
   Hello from Docker!
   This message shows that your installation appears to be working correctly.
   ```
   ```

3. **Navigation Links:**
   ```markdown
   ## Next Steps
   Continue with [Chapter 2 - Building Images](chapter2.md)

   [Previous: Setup](setup.md) | [Next: Deployment](deployment.md)
   ```

4. **Blockquotes for Notes:**
   ```markdown
   > **Note:** This command requires Docker 17.06 or later.

   > **Warning:** This will delete all containers!

   > **Tip:** Use `docker ps -a` to see stopped containers.
   ```

### Writing Style Guidelines

- **Tone:** Conversational and educational
- **Voice:** Direct address (second person: "you will learn")
- **Tense:** Present tense for actions, future for outcomes
- **Explanations:** Always explain *why* before *how*
- **Step Size:** Small, achievable steps with verification

**Example:**
```markdown
## Step 1 - Run Your First Container

Docker containers are lightweight, portable runtime environments.
Let's start by running the official "hello-world" container to verify
your installation is working correctly.

```bash
docker run hello-world
```

This command tells Docker to:
1. Search for the "hello-world" image locally
2. Download it from Docker Hub if not found
3. Create a container from the image
4. Run the container and display its output
5. Exit and stop the container
```

### Documentation Metadata

**Required at Tutorial Start:**
- Difficulty level (Beginner/Intermediate/Advanced)
- Time estimate (e.g., "Approximately 30 minutes")
- Prerequisites
- Learning objectives

**Optional but Common:**
- Platform requirements (Linux/Windows/macOS)
- Docker version requirements
- Infrastructure needs (CPU, RAM, disk space)
- External services needed

---

## Git Conventions

### `.gitignore` Patterns

**Root `.gitignore`:**
```gitignore
.vscode/
```

**Windows-Specific:**
- Comprehensive Visual Studio patterns (213 lines)
- Build artifacts (`bin/`, `obj/`, `*.dll`, `*.exe`)
- NuGet packages (`packages/`)
- SQL Server files (`*.mdf`, `*.ldf`)
- Node.js (`node_modules/`)
- Visual Studio cache (`.vs/`, `*.suo`, `*.user`)

**Java-Specific:**
- Maven target directory (`target/`)
- IDE files (`.idea/`, `*.iml`, `.classpath`, `.project`)

### `.gitattributes` (Windows)

```gitattributes
* text=auto

# Visual Studio solution and project files
*.sln text eol=crlf merge=union
*.csproj text eol=crlf merge=union

# Diff configurations
*.cs diff=csharp
*.java diff=java
```

### Commit Message Conventions

While the repository doesn't enforce strict commit message standards, observed patterns:

- **Format:** Present tense, imperative mood
- **Examples:**
  - "Add Java debugging tutorial"
  - "Fix typo in networking chapter"
  - "Update Windows container base images"
  - "Merge pull request #224 from user/branch"

### Branch Strategy

- **Main Branch:** `master` (historical repository)
- **Feature Branches:** Named descriptively (e.g., `update-votingapp-doc`)
- **Pull Requests:** Required for contributions
- **Sign-off:** All PRs must be signed per Docker contribution guidelines

### Contribution Workflow

1. **Fork Repository**
2. **Create Feature Branch**
3. **Make Changes**
4. **Test Tutorial Steps** (manual verification)
5. **Sign Commits:**
   ```bash
   git commit -s -m "Add feature"
   ```
6. **Submit Pull Request** with:
   - Description of changes
   - Tutorial tested on which platform(s)
   - Screenshots if UI-related

---

## Key Guidelines for AI Assistants

### Understanding Tutorial Context

1. **README.md Files Are Indexes, Not Complete Tutorials**
   - Always read linked chapters for full context
   - Don't assume README contains all information
   - Follow the progression: README → chapters → code

2. **Recognize Versioning Patterns**
   - **Windows tutorials:** `v1.0 → v1.1 → v1.2` is educational progression, not semantic versioning
   - **Source directories:** `v1-src → v2-src → v3-src` show incremental feature additions
   - Each version demonstrates specific Docker concepts

3. **Platform-Specific Awareness**
   - **Linux tutorials:** Use `bash`, Alpine/Ubuntu images, forward slashes
   - **Windows tutorials:** Use PowerShell, Windows Server Core images, backslashes, backtick line continuation
   - Don't mix platform conventions in the same tutorial

4. **Difficulty and Scope Indicators**
   - **Beginner:** Basic commands, single containers, step-by-step explanations
   - **Intermediate:** Multi-container apps, networking, volumes, compose
   - **Advanced:** Security features, orchestration, production patterns
   - Time estimates guide content depth (15 min = simple, 4 hours = comprehensive)

### Code Quality Standards

1. **Educational Code, Not Production Code**
   - Hardcoded credentials acceptable for demos (e.g., `MYSQL_ROOT_PASSWORD: password`)
   - Simplified error handling
   - Focus on demonstrating Docker features, not app complexity
   - Comments should explain Docker concepts, not code logic

2. **Sample Applications Should Be:**
   - Minimal (Flask app ~30 lines)
   - Single-purpose (demonstrate one concept)
   - Quick to build (minimize dependencies)
   - Easy to understand (avoid complex business logic)

3. **Dockerfile Best Practices in Tutorials:**
   ```dockerfile
   # ✅ Good: Educational, clear
   FROM alpine:3.5
   RUN apk add --no-cache python3
   COPY app.py /app/
   CMD ["python3", "/app/app.py"]

   # ❌ Avoid: Production optimizations that obscure learning
   FROM alpine:3.5 AS builder
   RUN apk add --no-cache --virtual .build-deps gcc musl-dev python3-dev \
       && pip install --no-cache-dir -r requirements.txt \
       && apk del .build-deps
   ```

### Documentation Best Practices

1. **Always Include Expected Output**
   - Learners need to verify success
   - Builds confidence
   - Helps troubleshooting

2. **Explain the "Why" Behind Commands**
   ```markdown
   # ✅ Good
   We'll use Alpine Linux because it's only 5MB, making it quick to download
   and ideal for learning Docker basics without waiting for large images.

   # ❌ Insufficient
   Use Alpine Linux.
   ```

3. **Progressive Disclosure**
   - Start simple, add complexity gradually
   - Introduce one new concept per section
   - Build on previous knowledge

4. **Navigation is Critical**
   - Link to next/previous chapters
   - Provide clear table of contents
   - Indicate progress through tutorial series

### Common Pitfalls to Avoid

1. **Don't Assume Docker Knowledge**
   - Always explain Docker-specific terms first use
   - Provide links to official Docker documentation
   - Include troubleshooting sections

2. **Don't Skip Platform Requirements**
   - Specify Windows version (Windows 10 Pro/Enterprise, Windows Server 2016+)
   - Mention Docker Desktop vs Docker Engine
   - Note Hyper-V requirements for Windows

3. **Don't Create Orphaned Containers**
   - Always include cleanup instructions
   - Use `--rm` flag in examples where appropriate
   - Provide "Clean Up" section at tutorial end

4. **Don't Mix Tutorial Styles**
   - Keep beginner tutorials step-by-step
   - Advanced tutorials can assume more knowledge
   - Match verbosity to difficulty level

### Working with Existing Tutorials

**When Updating a Tutorial:**

1. **Maintain Existing Structure**
   - Don't reorganize without good reason
   - Keep file naming consistent with directory
   - Preserve navigation links

2. **Update Technical Accuracy**
   - Check Docker version compatibility
   - Update deprecated commands
   - Verify base images are still available
   - Test on current Docker version

3. **Preserve Learning Flow**
   - Don't add advanced topics to beginner tutorials
   - Keep prerequisites accurate
   - Maintain progressive difficulty

4. **Update But Don't Over-Optimize**
   - Educational clarity > production best practices
   - Simplicity > efficiency
   - Learning value > code elegance

**When Creating New Tutorials:**

1. **Follow Established Patterns**
   - Use existing tutorials as templates
   - Match difficulty labels to content depth
   - Include all standard sections

2. **Choose Appropriate Location**
   - Match subject to existing directory
   - Consider creating new top-level directory only for major new topic
   - Maintain logical grouping

3. **Provide Complete Examples**
   - Include all necessary files
   - Test from scratch
   - Verify all links work

4. **Consider Internationalization**
   - Primary content in English
   - Welcome translations (e.g., `README_es.md`)
   - Keep code comments in English

---

## Common Tasks Reference

### For AI Assistants Working with This Repository

#### Task: Update a Tutorial for New Docker Version

```bash
# 1. Identify outdated commands
grep -r "docker-compose" beginner/  # Old standalone tool

# 2. Test tutorial steps
cd beginner/chapters/
# Follow README step-by-step

# 3. Update deprecated syntax
# OLD: docker-compose up
# NEW: docker compose up (Docker Compose V2)

# 4. Update version requirements
# Edit README.md prerequisites section

# 5. Verify all commands
docker version  # Check current version
```

#### Task: Add a New Sample Application

```bash
# 1. Create directory structure
mkdir -p new-tutorial/app/
cd new-tutorial/

# 2. Create standard files
touch README.md
touch app/Dockerfile
touch app/docker-compose.yml  # if multi-container
touch app/app.{py,js,java}    # application code

# 3. Follow naming conventions
# README.md, not readme.md or README.MD

# 4. Include standard sections in README.md:
# - Difficulty and time estimate
# - What You Will Learn
# - Prerequisites
# - Step-by-step instructions
# - Expected output for each command
# - Clean-up instructions
# - Next steps / related tutorials

# 5. Test thoroughly
cd app/
docker build -t test-app .
docker run --rm test-app
docker-compose up  # if applicable
docker-compose down
```

#### Task: Fix a Bug in Tutorial Instructions

```bash
# 1. Reproduce the issue
# Follow exact steps in tutorial

# 2. Identify the problem
# - Command syntax error?
# - Outdated image tag?
# - Missing prerequisite?
# - Platform-specific issue?

# 3. Fix in minimal way
# Preserve learning flow
# Don't over-engineer the fix

# 4. Update related sections
# - Update expected output if changed
# - Update screenshots if UI changed
# - Update troubleshooting section

# 5. Test fix on clean environment
docker system prune -a  # Clean slate
# Follow tutorial from beginning
```

#### Task: Add Windows Support to Linux Tutorial

```bash
# 1. Create Windows-specific directory or section
mkdir -p tutorial-name/windows/

# 2. Adapt commands
# Linux: export VAR=value
# Windows: $env:VAR="value"

# 3. Update Dockerfile base images
# FROM alpine:3.5
# FROM microsoft/windowsservercore

# 4. Add Windows prerequisites
# - Windows 10 Pro/Enterprise or Windows Server 2016+
# - Hyper-V enabled
# - Docker Desktop for Windows

# 5. Update .gitignore
# Add Windows-specific ignores to directory

# 6. Test on Windows
# Verify on actual Windows environment
```

#### Task: Create Translation of Tutorial

```bash
# 1. Copy original file
cp README.md README_es.md  # Spanish example

# 2. Translate documentation
# - Keep code blocks in English
# - Translate explanatory text
# - Translate section headings
# - Keep technical terms (e.g., "Docker", "container")

# 3. Link from main README
# Add at top: "Also available in: [Español](README_es.md)"

# 4. Maintain structure
# - Same sections
# - Same code examples
# - Same navigation

# 5. Keep translations updated
# When updating English version, update translations
```

#### Task: Troubleshoot Tutorial Issue Report

**Common Issues and Resolutions:**

| Issue | Likely Cause | Solution |
|-------|--------------|----------|
| "Image not found" | Docker Hub removed/renamed image | Update to current image tag |
| "Permission denied" | User not in docker group (Linux) | Add to prerequisites: `sudo usermod -aG docker $USER` |
| "Port already allocated" | Previous container still running | Add cleanup: `docker stop $(docker ps -q)` |
| "No such file or directory" | Wrong working directory | Clarify `cd` commands |
| Windows-specific: "Invalid switch" | Using Linux commands on Windows | Provide PowerShell alternative |
| "Connection refused" | Container not fully started | Add wait/health check |

**Issue Report Template Response:**

```markdown
Thank you for reporting this issue!

**Reproduced:** [Yes/No]

**Root Cause:** [Brief explanation]

**Fix Applied:**
- [Change 1]
- [Change 2]

**Tested On:**
- Docker version: [version]
- Platform: [Linux/Windows/macOS]
- Tutorial section: [specific file:line]

**Additional Changes:**
- Updated prerequisites
- Added troubleshooting note
- Updated expected output

Please verify the fix works for your environment.
```

---

## Additional Resources

### Official Documentation

- **Docker Docs:** https://docs.docker.com
- **Docker Hub:** https://hub.docker.com
- **Docker Blog:** https://www.docker.com/blog
- **Docker Community:** https://github.com/docker/community

### Repository Links

- **Issues:** https://github.com/dockersamples/labs/issues
- **Pull Requests:** https://github.com/dockersamples/labs/pulls
- **Contributing:** [contribute.md](contribute.md)
- **License:** [LICENSE](LICENSE) (Apache 2.0)

### Related Repositories

- **Docker Samples:** https://github.com/dockersamples
- **Docker Compose Samples:** https://github.com/docker/awesome-compose
- **Orchestration Workshop:** https://github.com/docker/labs/tree/master/Docker-Orchestration

---

## Changelog

### 2025-11-19 - Initial Creation

- Comprehensive repository analysis
- Documented all tutorial categories
- Identified patterns and conventions
- Created guidelines for AI assistants
- Added common tasks reference

---

## Notes for AI Assistants

### Quick Decision Matrix

**User asks to:** → **You should:**

- "Add new tutorial" → Follow [Common Tasks: Add New Sample Application](#task-add-a-new-sample-application)
- "Fix broken tutorial" → Follow [Common Tasks: Fix Bug](#task-fix-a-bug-in-tutorial-instructions)
- "Update for Docker v27" → Follow [Common Tasks: Update Tutorial](#task-update-a-tutorial-for-new-docker-version)
- "Explain codebase structure" → Reference [Directory Structure](#directory-structure)
- "What's in beginner tutorials?" → Reference [Tutorial Categories: Beginner](#1-beginner-track-beginner)
- "How to write good tutorial?" → Reference [Documentation Standards](#documentation-standards)
- "Why is code so simple?" → Explain: Educational repository, clarity over complexity
- "Should I add production features?" → No: Maintain educational focus

### Remember

- **This is a learning resource, not production code**
- **Clarity and educational value trump technical sophistication**
- **Every command should have expected output**
- **Progressive learning is more important than completeness**
- **Respect platform differences (Windows ≠ Linux)**
- **Test everything before documenting**
- **When in doubt, make it simpler**

---

*This document is maintained by AI assistants working with the Docker Labs repository. Last comprehensive update: 2025-11-19.*
