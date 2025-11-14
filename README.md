# Test MCP Registry

A test implementation of the v0.1 MCP (Model Context Protocol) Registry specification for use with GitHub Copilot.

## Overview

This registry provides a catalog of approved MCP servers that can be discovered and used in supported IDEs with GitHub Copilot. It follows the [v0.1 MCP Registry Specification](https://registry.modelcontextprotocol.io/docs#/operations/list-servers-v0.1).

## Included MCP Servers

### 1. GitHub MCP Server
- **Name**: `io.github.modelcontextprotocol/server-github`
- **Description**: Official GitHub MCP server for repository management, issues, and pull requests
- **Type**: Remote (hosted by GitHub)
- **URL**: `https://api.githubcopilot.com/mcp/`

### 2. Filesystem MCP Server
- **Name**: `io.github.modelcontextprotocol/server-filesystem`
- **Description**: MCP server for secure file system operations with configurable access controls
- **Type**: Local (npm package)
- **Package**: `@modelcontextprotocol/server-filesystem`

## Registry Endpoints

This registry implements the required v0.1 endpoints:

- `GET /v0.1/servers` - List all available MCP servers
- `GET /v0.1/servers/{serverName}/versions/latest` - Get latest version of a specific server
- `GET /v0.1/servers/{serverName}/versions/{version}` - Get specific version of a server

## Hosting with GitHub Pages

### Setup Instructions

1. **Create a new repository** on GitHub (e.g., `test-mcp-registry`)

2. **Upload these files** to your repository maintaining the directory structure:
   ```
   test-mcp-registry/
   ├── v0.1/
   │   ├── servers.json
   │   └── servers/
   │       ├── io.github.modelcontextprotocol.server-github/
   │       │   └── versions/
   │       │       ├── latest.json
   │       │       └── 1.0.0.json
   │       └── io.github.modelcontextprotocol.server-filesystem/
   │           └── versions/
   │               ├── latest.json
   │               └── 1.0.0.json
   └── README.md
   ```

3. **Enable GitHub Pages**:
   - Go to repository Settings → Pages
   - Source: Deploy from a branch
   - Branch: `main` (or `master`), folder: `/ (root)`
   - Click Save

4. **Access your registry**:
   - Your registry URL will be: `https://CharleneMcKeown.github.io/test-mcp-registry/v0.1/servers`

## Configuring in GitHub Organization

Once hosted, configure this registry in your GitHub Organization or Enterprise:

1. Go to **Organization Settings** → **Copilot** → **Policies**
2. Ensure **MCP servers in Copilot** is set to **Enabled**
3. In **MCP Registry URL**, enter:
   ```
   https://CharleneMcKeown.github.io/test-mcp-registry
   ```
4. Choose access policy:
   - **Allow all**: Users can access any MCP server (registry is for discovery only)
   - **Registry only**: Users can ONLY access servers listed in this registry
5. Click **Save**

## Testing Your Registry

### Test the Endpoints

Once hosted on GitHub Pages, test these URLs in your browser:

1. **List all servers**:
   ```
   https://CharleneMcKeown.github.io/test-mcp-registry/v0.1/servers
   ```

2. **Get GitHub server (latest)**:
   ```
   https://CharleneMcKeown.github.io/test-mcp-registry/v0.1/servers/io.github.modelcontextprotocol.server-github/versions/latest
   ```

3. **Get Filesystem server (specific version)**:
   ```
   https://CharleneMcKeown.github.io/test-mcp-registry/v0.1/servers/io.github.modelcontextprotocol.server-filesystem/versions/1.0.0
   ```

### Test in VS Code

1. Ensure you have VS Code (as of Nov 14, 2025, v0.1 support is available)
2. Configure your organization's MCP registry URL
3. Open Command Palette: `MCP: Browse Servers`
4. You should see the servers from your registry listed

## Adding More Servers

To add a new server to your registry:

1. **Add to the main list** (`v0.1/servers.json`):
   - Add a new server object to the `servers` array
   - Increment the `metadata.count`

2. **Create version files**:
   - Create directory: `v0.1/servers/{server-name}/versions/`
   - Add `latest.json` and specific version files (e.g., `1.0.0.json`)

3. **Required fields**:
   - `server.name`: Reverse DNS identifier (e.g., `com.example/my-server`)
   - `server.description`: Brief description
   - `server.version`: Version string
   - `server.packages` OR `server.remotes`: How the server is accessed

## IDE Support for v0.1

| IDE           | v0.1 Support Date |
| ------------- | ----------------- |
| VS Code Insiders | Oct 23, 2025 |
| Visual Studio | Nov 5, 2025 |
| **VS Code** | **Nov 14, 2025** ✅ |
| Eclipse | Dec 2025 |
| JetBrains IDEs | Dec 2025 |
| Xcode | Dec 2025 |

## Security Considerations

- Registry must be served over HTTPS (GitHub Pages provides this automatically)
- When using "Registry only" mode, only servers listed here can be accessed
- Current enforcement is based on server name/ID matching
- For highest security, disable MCP servers entirely until strict enforcement is available

## Resources

- [GitHub Docs: Configure MCP Server Access](https://docs.github.com/en/copilot/how-tos/administer-copilot/configure-mcp-server-access)
- [MCP Registry Specification v0.1](https://registry.modelcontextprotocol.io/docs#/operations/list-servers-v0.1)
- [Official MCP Registry (Open Source)](https://github.com/modelcontextprotocol/registry)
- [GitHub Blog: How to Find, Install, and Manage MCP Servers](https://github.blog/ai-and-ml/generative-ai/how-to-find-install-and-manage-mcp-servers-with-the-github-mcp-registry/)

## License

This is a test registry for demonstration purposes. Adjust as needed for your organization's requirements.

---

**Created**: November 14, 2025  
**Author**: Charlene McKeown  
**Specification**: MCP Registry v0.1
