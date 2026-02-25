# Nuitka Colab Executable Builder

This repository contains a GitHub Action to automatically build a standalone executable from a Python script (`hello.py`) using Nuitka. 

Because Google Colab runs on Ubuntu Linux, this workflow deliberately compiles on `ubuntu-latest` so the resulting binary is fully compatible.

## How to run the executable in Google Colab

1. Go to the **Actions** tab in this repository.
2. Click on the latest workflow run and download the **`colab-executable`** artifact (it will download as a zip).
3. Extract the ZIP on your computer to get the `hello.bin` executable file.
4. Upload `hello.bin` to your Google Colab file browser.
5. Create a new code cell in Colab and run the following commands to grant execution permissions and execute it:

```bash
!chmod +x hello.bin
!./hello.bin
```
