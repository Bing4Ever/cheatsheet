# 🚀 Conda 使用样例

### 1. 创建并激活一个环境
```bash
conda create -n myenv python=3.10
conda activate myenv
```
👉 现在你就在一个隔离的 Python 3.10 环境中，可以自由安装包而不影响全局。

---

### 2. 安装科学计算库
```bash
conda install numpy pandas matplotlib
```
👉 一次性安装多个包，常见于数据科学项目。

---

### 3. 导出环境配置
```bash
conda env export > environment.yml
```
👉 生成 `environment.yml` 文件，包含当前环境的所有依赖信息。

---

### 4. 在另一台电脑复现环境
```bash
conda env create -f environment.yml
```
👉 通过 `environment.yml` 文件快速复现相同的开发环境，保证团队一致性。

---

### 5. 删除环境
```bash
conda remove -n myenv --all
```
👉 当某个环境不再使用时，可以彻底删除。

---

### 6. 更新环境中的某个包
```bash
conda update numpy
```
👉 将 numpy 更新到仓库中可用的最新版本。
