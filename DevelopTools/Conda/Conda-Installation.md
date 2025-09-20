# 🖥️ Conda 安装指南

Conda 的安装主要有两种方式：  
- **Anaconda**：功能完整，自带大量科学计算库（推荐科研人员、初学者）。  
- **Miniconda**：轻量级，只包含 Conda 和基础依赖（推荐开发者）。  

---

## 1️⃣ 安装 Miniconda（推荐）
1. 访问官网：[Miniconda 下载页面](https://docs.conda.io/en/latest/miniconda.html)  
2. 根据操作系统下载对应安装包：  
   - Windows: `.exe` 安装程序  
   - macOS: `.pkg` 或 `.sh`  
   - Linux: `.sh`  

3. 安装示例（Linux/macOS）：
```bash
# 下载 Miniconda 安装脚本
wget https://repo.anaconda.com/miniconda/Miniconda3-latest-Linux-x86_64.sh

# 赋予执行权限
chmod +x Miniconda3-latest-Linux-x86_64.sh

# 执行安装
./Miniconda3-latest-Linux-x86_64.sh
```

4. 安装完成后，验证：
```bash
conda --version
```

---

## 2️⃣ 安装 Anaconda
1. 访问官网：[Anaconda 下载页面](https://www.anaconda.com/download)  
2. 选择对应系统下载并安装。  
3. 安装完成后，验证：
```bash
conda --version
```

---

## 3️⃣ 环境变量配置
安装完成后，如果命令不可用，可以手动将 Conda 添加到系统 PATH：  

- **Linux / macOS**：
```bash
export PATH="$HOME/miniconda3/bin:$PATH"
```

- **Windows**：在安装时勾选 *“Add to PATH”*，或手动添加：  
```
C:\Users\<用户名>\miniconda3\Scripts
```

---

## 4️⃣ 更新 Conda
安装完成后，建议第一时间更新：
```bash
conda update conda
```

---

## ✅ 总结
- **开发者** 建议使用 **Miniconda**，更灵活。  
- **科研人员 / 学习者** 建议使用 **Anaconda**，开箱即用。  
