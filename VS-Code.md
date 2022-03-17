## Configuração
Configuração do meu editor de código:

```json
{
  // Workbench
  "workbench.iconTheme": "material-icon-theme",
  "workbench.colorTheme": "GitHub Dark Default",
  "workbench.startupEditor": "newUntitledFile",
  "workbench.editor.labelFormat": "short",
  "breadcrumbs.enabled": true,
  "extensions.ignoreRecommendations": true,
  "window.zoomLevel": -1,
  "javascript.updateImportsOnFileMove.enabled": "always",
  "security.workspace.trust.untrustedFiles": "newWindow",

  "files.exclude": {
    "**/.git": true,
    "**/.svn": true,
    "**/.hg": true,
    "**/CVS": true,
    "**/.DS_Store": true
  },

  "files.associations": {
    ".sequelizerc": "javascript",
    ".stylelintrc": "json",
    ".prettierrc": "json",
    "*.tsx": "typescriptreact",
    ".env.*": "dotenv"
  },

  // Editor
  "editor.formatOnSave": true,
  "editor.tabSize": 2,
  "editor.fontSize": 16,
  "editor.lineHeight": 22,
  "editor.fontLigatures": true,
  "editor.semanticHighlighting.enabled": false,
  "editor.defaultFormatter": "esbenp.prettier-vscode",
  "editor.renderLineHighlight": "gutter",
  "editor.parameterHints.enabled": false,
  "editor.suggestSelection": "first",
  "editor.rulers": [80, 120],
  "editor.codeActionsOnSave": {
    "source.fixAll.eslint": true
  },

  "explorer.compactFolders": false,
  "explorer.confirmDragAndDrop": false,
  "explorer.confirmDelete": false,

  "[prisma]": {
    "editor.formatOnSave": true
  },

  "[javascript]": {
    "editor.defaultFormatter": "esbenp.prettier-vscode"
  },

  "emmet.syntaxProfiles": { "javascript": "jsx" },
  "emmet.includeLanguages": { "javascript": "javascriptreact" },

  "javascript.suggest.autoImports": true,
  "typescript.tsserver.log": "off",
  "typescript.suggest.autoImports": true,
  "screencastMode.onlyKeyboardShortcuts": true,
  "typescript.updateImportsOnFileMove.enabled": "never",

  // Git
  "git.enableSmartCommit": true,
  "git.autofetch": true,

  // CodeSnap Extension
  "codesnap.backgroundColor": "transparent",
  "codesnap.transparentBackground": true,
  "codesnap.boxShadow": "0 0 0",

  // LiveServer Extension
  "liveServer.settings.donotVerifyTags": true,

  // Terminal
  "terminal.integrated.fontSize": 14,
  "terminal.integrated.showExitAlert": false,
  "terminal.integrated.fontFamily": "monospace",
  "terminal.integrated.profiles.windows": {
    "PowerShell": {
      "source": "PowerShell",
      "icon": "terminal-powershell"
    },
    "Command Prompt": {
      "path": [
        "${env:windir}\\Sysnative\\cmd.exe",
        "${env:windir}\\System32\\cmd.exe"
      ],
      "args": [],
      "icon": "terminal-cmd"
    },
    "Git Bash": {
      "source": "Git Bash"
    },
    "Ubuntu-20.04 (WSL)": {
      "path": "C:\\WINDOWS\\System32\\wsl.exe",
      "args": ["-d", "Ubuntu-20.04"]
    }
  },
  "terminal.integrated.defaultProfile.windows": "Command Prompt"
}
```

## Extensões
Para gerar a lista de extensões instaladas no seu editor basta executar no terminal:
```bash
code --list-extensions
```
Lista:
```bash
adpyke.codesnap
bradlc.vscode-tailwindcss
dbaeumer.vscode-eslint
esbenp.prettier-vscode
GitHub.github-vscode-theme
humao.rest-client
ms-azuretools.vscode-docker
ms-vscode-remote.remote-wsl
ms-vscode.vscode-typescript-next
naumovs.color-highlight
PKief.material-icon-theme
Prisma.prisma
ritwickdey.LiveServer
vscode-icons-team.vscode-icons
wayou.vscode-todo-highlight
```