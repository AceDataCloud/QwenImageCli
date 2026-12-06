# Qwen Image CLI

Generate and edit images with Qwen Image 3 via Ace Data Cloud. Install the CLI and inspect its built-in model list:

```bash
python -m pip install qwen-image-cli
qwen-image models
```

Copy your raw [application API key](https://platform.acedata.cloud/console/applications?utm_source=github&utm_medium=referral&utm_campaign=evergreen) and set it in the shell that runs the CLI:

```bash
export ACEDATACLOUD_API_TOKEN="YOUR_APPLICATION_API_KEY"
```

After checking [Qwen Image pricing](https://platform.acedata.cloud/services/qwen-image?utm_source=github&utm_medium=referral&utm_campaign=evergreen), submit one image request:

```bash
qwen-image generate "A blue ceramic mug on a white table" --size '1024*1024'
```

Open the returned image URL. If the command returns a task ID, use `qwen-image task TASK_ID` with that same ID until the task finishes. To edit an existing image, pass its HTTPS URL:

```bash
qwen-image edit "Restyle as a watercolor" -i https://example.com/reference.png
```

Supports `qwen-image-3.0` and `qwen-image-3.0-pro`.
