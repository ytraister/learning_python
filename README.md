# Easy Python（V3.0）—— Python 动手练习项目

forked from [comet1910/easy-python](https://github.com/comet1910/easy-python)

一个通过大量编程练习来系统学习 Python 的实践项目，覆盖从基础语法到高级特性的完整知识体系

## 项目简介

本项目采用「**先学后练、逐节巩固**」的方式，将 Python 核心知识拆分为 12 个章节、**266 道编程练习题**

每一道题对应课程中的一个小节知识点，学完一节、练一题，层层递进

- **视频教程**：配套尚硅谷 B 站视频教程 [BV1tDsgzxECr](https://www.bilibili.com/video/BV1tDsgzxECr/)
- **学习资料**：配套课程文档  `尚硅谷大模型技术之 Python（V3.0).lake` （语雀文档）
- **练习题**：`codeTrain/` 目录，按章节存放，每道题包含题目描述和 TODO 代码框架
- **参考答案**：`answer/` 目录，提供每道题的完整参考实现

## 目录结构

```
easy-python/
├── codeTrain/                            # 练习题（动手写代码的地方）
│   ├── ch03_Python 核心基础/
│   ├── ch04_流程控制语句/
│   ├── ch05_函数/
│   ├── ch06_数据容器/
│   ├── ch07_面向对象/
│   ├── ch08_函数进阶/
│   ├── ch09_异常处理/
│   ├── ch10_包与模块/
│   ├── ch11_迭代器与生成器/
│   ├── ch12_文件操作/
│   ├── ch13_进程与线程/
│   └── ch14_协程/
├── answer/                                # 参考答案（结构与 codeTrain 一致）
├── 尚硅谷大模型技术之 Python（V3.0).lake   # 配套课程文档 （语雀文档）
└── .gitignore
```

## 使用方法

### 1. 环境准备

本项目推荐使用 Python 3.13：

```bash
# 克隆项目
git clone <repo-url>
cd easy-python
```

### 2. 学习流程

1. **阅读课程文档**：注册并导入 `语雀` 文档，学习对应章节的知识点；
2. **动手写代码**：进入 `codeTrain/` 下对应的章节目录，打开 `.py` 文件，在 `TODO` 标记处编写代码；
3. **对照答案**：完成练习后，查看 `answer/` 目录下同名文件的参考答案，对比学习；
4. **运行验证**：直接运行 `.py` 文件验证结果；

```bash
# 示例：做第3章第1题
python codeTrain/ch03/q01_字面量_概述.py

# 查看参考答案
cat answer/ch03/q01_字面量_概述.py
```

## 适用人群

- Python 初学者，希望通过大量练习巩固基础知识
- 有编程经验但想系统学习 Python 的开发者
- 作为 Python 教学或培训的配套练习材料

