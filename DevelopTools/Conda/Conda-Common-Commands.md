# 🛠️ Conda 常用指令

以下是 Conda 的常用命令，适合日常开发使用：

```bash
# 查看 Conda 版本
conda --version

# 创建一个新环境并指定 Python 版本
conda create -n myenv python=3.10

# 激活环境
conda activate myenv

# 退出环境
conda deactivate

# 查看已有环境列表
conda env list

# 安装包
conda install numpy pandas

# 卸载包
conda remove numpy

# 更新某个包
conda update numpy

# 更新 Conda 本身
conda update conda

# 删除环境
conda remove -n myenv --all

# 从 environment.yml 文件创建环境
conda env create -f environment.yml

# 导出当前环境到 environment.yml
conda env export > environment.yml
```

其他请参考 [官方文档](https://docs.conda.io/projects/conda/en/latest/user-guide/getting-started.html)