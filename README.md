![Common Dev Container Docker image version](https://img.shields.io/docker/v/wilda/common-devcontainer?sort=date&arch=arm64&style=social&logo=docker&label=common-devcontainer) &nbsp; &nbsp;
![Java Dev Container Docker image version](https://img.shields.io/docker/v/wilda/java-devcontainer?sort=date&arch=arm64&style=social&logo=docker&label=java-devcontainer)

# the-cave
Dev containers images to do development for the bear corp

# Included tools

## OpenCode

All images ship with the [OpenCode](https://opencode.ai) CLI (installed from GitHub releases via the [`devcontainers-extra/opencode`](https://github.com/devcontainers-extra/features/tree/main/src/opencode) feature) and a default configuration at `/home/vscode/.config/opencode/opencode.jsonc`:

- image inputs are auto-resized before being sent to the model (workaround for the OVHcloud endpoint stream cutoffs)
- compaction starts a bit earlier than the default (25 % buffer)
- every shell command requires approval

The `ovhcloud` provider is built into the OpenCode catalog: provide the API key as an environment variable, e.g. in the consuming project's `devcontainer.json`:

```json
"remoteEnv": {
  "OVHCLOUD_API_KEY": "${localEnv:OVHCLOUD_API_KEY}"
}
```

Then pick a model with `/models` inside OpenCode. No API key is ever stored in the images.

# Useful commands

- test locally the image with build with a given `devcontainer` folder:
   - `devcontainer up --workspace-folder .` 
   - `devcontainer up --remove-existing-container --workspace-folder .`
- execute a command in a running devcontainer container:
   - `devcontainer exec --workspace-folder . mvn --version`
- build and push the resulting image from devcontainer configuration:
   - `devcontainer build --workspace-folder . --push true --image-name wilda/java-devcontainer:26.1.1`