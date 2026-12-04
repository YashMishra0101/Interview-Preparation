## Why pnpm instead of npm?

### 1. Faster Installation

pnpm stores downloaded packages in a global content-addressable store and reuses them across multiple projects instead of downloading and copying the same packages repeatedly. This reduces installation time.

### 2. Disk Space Efficiency

npm generally creates separate copies of dependencies for each project. pnpm uses hard links to connect dependency files in our project's `node_modules` with its global store, avoiding duplicate physical copies.

This reduces actual disk space usage, although the displayed size of `node_modules` may remain the same.

### 3. Strict Dependency Management (Phantom Dependencies)

A phantom dependency is a dependency that we use directly in our project without declaring it in `package.json`.

For example, suppose we install dependency A, which internally depends on dependency B.

- npm: May allow us to use dependency B directly without declaring it.
- pnpm: Normally prevents us from using dependency B directly unless we explicitly declare it in `package.json`.

This makes dependency management more reliable and prevents unexpected dependency-related errors.

### 4. Installation Security

Some packages contain scripts that automatically execute during installation. These scripts could potentially execute malicious code or install malware.

pnpm blocks unapproved dependency installation scripts and requires explicit approval before allowing them to run.

Note: pnpm introduced blocking dependency installation scripts by default in pnpm 10, while npm introduced default script approval requirements in npm 12. Therefore, this security feature is no longer an exclusive advantage of pnpm.

Main reasons for choosing pnpm: Faster installation, reduced disk space usage, and stricter dependency management.