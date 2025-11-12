# Gensyn CodeAssist Setup Guide

A comprehensive guide to installing and setting up Gensyn CodeAssist on Windows using WSL2 and Ubuntu.

Join Our Tg For More Update: [Early Drop🙏](https://t.me/vaivaicrypto)

## 📋 Prerequisites

- Windows 10/11
- Administrator access
- Internet connection

## 🛠️ Step 1: Install WSL with Ubuntu

### 1. Enable WSL
Open PowerShell as Administrator and run:
```bash
wsl --install
```

### 2. Restart Your Computer
After installation, Windows will prompt you to restart. Do so to complete the setup.

### 3. Set Up Ubuntu
After reboot:
- Insatll ubuntu app From [Microsoft Store](https://apps.microsoft.com/detail/9pdxgncfsczv?hl=en-GB&gl=IN)
- Ubuntu will launch automatically
- Create a username and password for your Linux environment

### 4. Update Ubuntu
Once inside Ubuntu, run:
```bash
sudo apt update && sudo apt upgrade
```

## 🔑 Hugging Face Token Setup

CodeAssist uses Hugging Face tokens for authentication and model uploads.

1. Visit your [Hugging Face profile](https://huggingface.co/) > Settings > Access Tokens
2. Generate a New Token** with 'Write' access
3. Copy the token string
4. When starting CodeAssist, paste the token when prompted

## 🐳 Docker & Python Installation

### 1. Update Package List
```bash
sudo apt update
```

### 2. Install Docker
Download and install Docker Desktop for Windows:
- [Docker Desktop Installation Guide](https://docs.docker.com/desktop/setup/install/windows-install/)

### 3. Install Python
```bash
sudo apt install python3 python3-pip -y
```

### 4. Verify Installation
```bash
python3 --version
pip3 --version
```

### 5. Set Python Alias
```bash
echo "alias python=python3" >> ~/.bashrc
source ~/.bashrc
```

## ⚡ UV Installation

UV is a lightweight dependency manager used to handle the project's Python environment.

Install UV inside your WSL2 terminal:
```bash
curl -LsSf https://astral.sh/uv/install.sh | sh
```

## 📥 CodeAssist Installation

### Clone the Repository
```bash
git clone https://github.com/gensyn-ai/codeassist.git
cd codeassist
```

## 🚀 Running CodeAssist

### 1. Start CodeAssist
```bash
uv run run.py
```

### 2. Set Hugging Face Token
Enter your Hugging Face write token when prompted.

### 3. Access the Interface
CodeAssist automatically launches in your browser. If it doesn't, manually visit:
```
http://localhost:3000
```

### 4. Login
Use your **Gensyn registered email** to login.

### 5. Start Solving Problems
- Open CodeAssist and start solving problems to earn points
- Check your progress on the [Gensyn Dashboard](https://dashboard.gensyn.ai/)

## 🎉 Success!

You're now ready to use Gensyn CodeAssist. Happy coding!

## 📚 Additional Resources

- [Gensyn Dashboard](https://dashboard.gensyn.ai/)
- [CodeAssist GitHub Repository](https://github.com/gensyn-ai/codeassist)
- [Docker Documentation](https://docs.docker.com/)
- [Hugging Face Documentation](https://huggingface.co/docs)

## ⚠️ Troubleshooting

If you encounter any issues:
1. Ensure WSL2 is properly installed and updated
2. Verify Docker Desktop is running
3. Check that Python and UV are correctly installed
4. Confirm your Hugging Face token has write permissions

---

Note:This guide is for Windows users. Linux and macOS users may have different installation steps.
