# MkDocs-with-Remote-Containers

A template repository for writing [MkDocs](https://www.mkdocs.org) documents in a VS Code [Dev Container](https://marketplace.visualstudio.com/items?itemName=ms-vscode-remote.remote-containers). Serve the site with one shortcut, preview it inside VS Code or in Chrome, and see your edits reload live.

![Demo](./img/image.gif)

## Requirements

- VS Code, or a VS Code based IDE such as Cursor
- The [Dev Containers](https://marketplace.visualstudio.com/items?itemName=ms-vscode-remote.remote-containers) extension
- Docker
- Google Chrome (only for the Chrome preview)
- Port `8000` free on your machine

## Usage

1. [Generate](https://github.com/hitsumabushi845/MkDocs-with-Remote-Containers/generate) a new repository from this template.
2. Clone it and open it in VS Code.
3. Open the Command Palette (`Cmd + Shift + P` on macOS, `Ctrl + Shift + P` on Windows and Linux) and run `Dev Containers: Reopen in Container`.
4. Start the preview in one of two ways. Both run `mkdocs serve` and open `http://127.0.0.1:8000`.
   - **Inside VS Code:** run the build task (`Cmd + Shift + B` on macOS, `Ctrl + Shift + B` on Windows and Linux). The site opens in a Simple Browser tab.
   - **In Chrome:** open the `Run and Debug` view in the side bar and run `Launch Chrome against localhost`.
5. Edit the files under `docs/`. The page reloads when you save.
6. Stop the preview.
   - **Inside VS Code:** run `Tasks: Terminate Task` from the Command Palette and choose `mkdocs-serve`.
   - **In Chrome:** click the `Stop` button in the debug toolbar. This stops `mkdocs serve` and closes the browser.

## Customization

### Add MkDocs plugins or themes

1. Add the package names to [`.devcontainer/requirements.txt`](./.devcontainer/requirements.txt).
2. If a package needs system libraries, uncomment and edit the example in [`.devcontainer/Dockerfile`](./.devcontainer/Dockerfile).
3. Run `Dev Containers: Rebuild Container` from the Command Palette.
4. Enable the plugin or theme in [`mkdocs.yml`](./mkdocs.yml).

Packages are installed when the image is built, so changes to `requirements.txt` take effect only after a rebuild.

### Files

| Path             | Purpose                                                  |
| ---------------- | -------------------------------------------------------- |
| `docs/`          | Your documents                                           |
| `mkdocs.yml`     | MkDocs configuration                                     |
| `.devcontainer/` | Container image, Python packages, and VS Code extensions |
| `.vscode/`       | The preview tasks and the Chrome debug configuration     |

## Troubleshooting

- **The container fails to start with a port error.** Another process is using port `8000` on your machine. Stop it, then reopen the container.

## **License**

[MIT](./LICENSE)
