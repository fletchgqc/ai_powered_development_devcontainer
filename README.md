# AI-Powered Development Sandbox

This repository provides a secure development container environment for safely using AI-powered development tools, including auto-apply features from LLMs (Large Language Models) like GitHub Copilot, Cursor AI, and similar tools.

## 🛡️ Security Features

### File System Isolation
The Docker container **prevents file changes on your host machine**. All modifications are contained within the container environment, ensuring your local system remains untouched. This provides a safe sandbox where AI tools can make aggressive code changes without risk to your actual projects.

### Network Security
Internet domains need to be **explicitly whitelisted for access**. The container implements restrictive firewall rules that:
- Block all outbound internet connections by default
- Only allow connections to pre-approved services
- Prevent data exfiltration or unauthorized network access
- Maintain secure connectivity to essential development services

## 📁 Repository Files

### Core Container Configuration
- **`.devcontainer/devcontainer.json`** - VS Code/Cursor dev container configuration
  - Defines the container name, build settings, and IDE customizations
  - Configures extensions (ESLint, Prettier) and editor settings
  - Sets up the container environment and user permissions

- **`.devcontainer/Dockerfile`** - Container image definition
  - Based on Ubuntu 24.04 with Node.js 24
  - Installs essential development tools and network security utilities
  - Configures a non-root `node` user with limited privileges
  - Sets up capabilities for network management without full sudo access

### Security Scripts
- **`.devcontainer/secure-network.sh`** - Network security configuration
  - Configures iptables firewall rules on container startup
  - Creates IP allowlists for approved services (GitHub, npm, Anthropic API, etc.)
  - Blocks unauthorized outbound connections
  - Tests connectivity to ensure proper security setup

- **`.devcontainer/test-firewall.sh`** - Firewall testing and debugging
  - Displays current firewall rules and IP sets
  - Tests connectivity to allowed and blocked services
  - Provides debugging information for network configuration

### Build Configuration
- **`.dockerignore`** - Docker build exclusions
  - Excludes common development artifacts from the container build
  - Prevents unnecessary files from being copied into the container

- **`LICENSE`** - Repository license information

## 🚀 Getting Started

### Prerequisites
- [Visual Studio Code](https://code.visualstudio.com/) or [Cursor](https://cursor.sh/)
- [Docker](https://www.docker.com/get-started)
- Dev Containers extension for your editor

### Using with VS Code

1. **Install the Dev Containers extension**:
   - Open VS Code
   - Go to Extensions (Ctrl+Shift+X)
   - Search for "Dev Containers" by Microsoft
   - Install the extension

2. **Open the repository**:
   ```bash
   git clone <repository-url>
   cd ai_powered_development_devcontainer
   code .
   ```

3. **Start the dev container**:
   - Press `Ctrl+Shift+P` to open the command palette
   - Type "Dev Containers: Reopen in Container"
   - Select the command and wait for the container to build and start

### Using with Cursor

1. **Install the Dev Containers extension**:
   - Open Cursor
   - Go to Extensions (Ctrl+Shift+X)
   - Search for "Dev Containers"
   - Install the extension

2. **Open the repository**:
   ```bash
   git clone <repository-url>
   cd ai_powered_development_devcontainer
   cursor .
   ```

3. **Start the dev container**:
   - Press `Ctrl+Shift+P` to open the command palette
   - Type "Dev Containers: Reopen in Container"
   - Select the command and wait for the container to build and start

### First Time Setup

When the container starts for the first time:
1. The security script will automatically configure network restrictions
2. You'll see output confirming the firewall setup
3. The container will test connectivity to ensure proper configuration

## 🌐 Network Access

### Whitelisted Services
The following domains are pre-configured for access:
- `github.com` - Git repository access
- `api.github.com` - GitHub API access
- `registry.npmjs.org` - npm package registry
- `api.anthropic.com` - Anthropic API for AI services
- `marketplace.visualstudio.com` - VS Code extensions
- `vscode.blob.core.windows.net` - VS Code resources
- `update.code.visualstudio.com` - VS Code updates

### Adding New Domains
To whitelist additional domains:
1. Edit `.devcontainer/secure-network.sh`
2. Add the domain to the `ALLOWED_SERVICES` array
3. Rebuild the container or restart it to apply changes

### Testing Network Security
Run the test script inside the container:
```bash
.devcontainer/test-firewall.sh
```

This will verify that:
- ✅ Allowed services are accessible
- ❌ Blocked services are properly restricted
- 🔍 Firewall rules are correctly applied

## 💡 Usage Tips

1. **Safe AI Experimentation**: Use this environment to test aggressive AI-powered development features without fear of damaging your local files

2. **Isolated Development**: Perfect for trying new tools, frameworks, or experimental code generation

3. **Security Testing**: Validate that AI tools respect network boundaries and don't attempt unauthorized connections

4. **Learning Environment**: Great for learning about containerization, network security, and development environment isolation

## ⚠️ Important Notes

- All work is contained within the container - remember to commit and push changes to preserve your work
- The container resets when rebuilt, so use version control for persistence
- Network restrictions may require adjustments for specific development needs
- Some AI services may require API keys - store them securely within the container environment

## 🤝 Contributing

Feel free to contribute improvements to the security configuration, add support for additional development tools, or enhance the documentation.
