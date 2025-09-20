# 📚 技术知识库

本仓库收集了日常开发中遇到的 **问题与解答 (Q&A)**，用于快速查找和复用。  
内容涵盖 **编程语言、云计算、DevOps、数据库、投资、工具使用** 等多个方向。  

---

## 📂 目录
- [编程相关](#编程相关)
- [云计算与DevOps](#云计算与devops)
- [数据库](#数据库)
- [AI 与自动化](#ai-与自动化)
- [投资与金融](#投资与金融)
- [工具使用指南](#工具使用指南)

---

## 编程相关
### Q1. 如何在 C# 中分割字符串 `"test_123"`？
**Answer:**  
可以使用 `Split` 方法：
```csharp
string input = "test_123";
string[] parts = input.Split('_');
string first = parts[0]; // test
string second = parts[1]; // 123
