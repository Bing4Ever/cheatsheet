# ⚠️ Conda 命令无法识别问题

如果你在 Windows PowerShell 或 CMD 中运行 `conda` 时出现以下错误：

```
The term 'conda' is not recognized as the name of a cmdlet,
```

说明 **当前终端无法识别 `conda` 命令**。

---

## 🔎 常见原因
1. **Conda 没有正确安装**  
   👉 只下载了安装包，但未完成安装。  

2. **环境变量 (PATH) 未配置**  
   👉 Windows 安装时没有勾选 *“Add Anaconda/Miniconda to PATH”*。  

3. **终端没有初始化 Conda**  
   👉 Conda 需要在终端启动时执行 `conda init`。  

---

## 🛠️ 解决方法

### 方法 1：检查安装目录
默认路径：  
- Anaconda: `C:\Users\<用户名>\Anaconda3`  
- Miniconda: `C:\Users\<用户名>\miniconda3`  

确认是否存在：  
```
<安装目录>\Scripts\conda.exe
```

---

### 方法 2：配置环境变量
将以下路径添加到 Windows 系统环境变量 **PATH**：  
```
C:\Users\<用户名>\miniconda3
C:\Users\<用户名>\miniconda3\Scripts
```

---

### 方法 3：重新初始化 Conda
在 PowerShell 或 CMD 中执行：  
```powershell
# 初始化 PowerShell
C:\Users\<用户名>\miniconda3\Scripts\conda init powershell

# 或初始化 CMD
C:\Users\<用户名>\miniconda3\Scripts\conda init cmd.exe
```
执行后 **重启终端**，再运行：  
```powershell
conda --version
```

---

### 方法 4：使用完整路径
如果不想改 PATH，可以直接运行：  
```powershell
C:\Users\<用户名>\miniconda3\Scripts\conda.exe --version
```

---

## ✅ 建议
- 新安装 Conda 后，第一步执行：  
  ```powershell
  conda init powershell
  ```
- 然后关闭并重新打开 PowerShell，再尝试运行：  
  ```powershell
  conda --version
  ```

这样一般即可解决问题。
