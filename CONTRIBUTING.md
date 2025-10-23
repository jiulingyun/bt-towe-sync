# 贡献指南

感谢你对宝塔多服务器同步备份插件的关注！

## 🤝 如何贡献

### 报告Bug

如果你发现了Bug，请：

1. 在 [Gitee Issues](https://gitee.com/your-username/remoteback/issues) 中搜索，确认问题尚未被报告
2. 创建新的Issue，包含以下信息：
   - Bug的详细描述
   - 复现步骤
   - 预期行为
   - 实际行为
   - 系统环境（OS版本、宝塔版本、Python版本）
   - 相关日志截图

### 提交功能建议

1. 在Issues中描述你的想法
2. 说明这个功能的使用场景
3. 如果可能，提供实现思路

### 提交代码

1. **Fork项目**
   ```bash
   # 在Gitee上点击Fork按钮
   ```

2. **克隆到本地**
   ```bash
   git clone https://gitee.com/your-username/remoteback.git
   cd remoteback
   ```

3. **创建分支**
   ```bash
   git checkout -b feature/your-feature-name
   # 或
   git checkout -b fix/your-bug-fix
   ```

4. **编写代码**
   - 遵循项目的代码风格
   - 添加必要的注释
   - 更新相关文档

5. **测试**
   ```bash
   # 在开发环境中测试你的修改
   python3 schedule.py check_sync
   ```

6. **提交**
   ```bash
   git add .
   git commit -m "feat: 添加xxx功能"
   # 或
   git commit -m "fix: 修复xxx问题"
   ```

7. **推送**
   ```bash
   git push origin feature/your-feature-name
   ```

8. **创建Pull Request**
   - 在Gitee上创建PR
   - 描述你的修改
   - 关联相关Issue

---

## 📝 代码规范

### Python代码风格

- 遵循 PEP 8 规范
- 使用4空格缩进
- 函数和类添加文档字符串
- 适当的类型提示

**示例：**
```python
def sync_domains(self, site_id: int, site_name: str, all_domains: List[Dict]) -> None:
    """
    同步网站的所有域名到目标服务器
    :param site_id: 目标服务器上的站点ID
    :param site_name: 站点名称（主域名）
    :param all_domains: 所有域名列表
    :return: None
    """
    pass
```

### JavaScript代码风格

- 使用4空格缩进
- 使用驼峰命名
- 添加必要的注释

**示例：**
```javascript
/**
 * 强制设置布局样式
 */
function forceLayoutStyles() {
    // 实现代码
}
```

### 日志输出规范

使用图标化日志：
```python
helpr.write_log("✅ 操作成功")
helpr.write_log_error("❌ 操作失败")
helpr.write_log("⚠️ 警告信息")
helpr.write_log("📋 步骤信息")
```

---

## 🧪 测试

### 测试前准备

1. 准备两台安装了宝塔的Linux服务器
2. 确保网络互通
3. 开启目标服务器API接口

### 测试流程

1. **功能测试**
   - 测试添加配置
   - 测试编辑配置
   - 测试删除配置
   - 测试启动/停止服务
   - 测试直接运行

2. **同步测试**
   - 测试网站同步
   - 测试数据库同步
   - 测试FTP同步
   - 测试计划任务同步
   - 测试域名同步

3. **异常测试**
   - 测试网络断开
   - 测试API密钥错误
   - 测试周期过短
   - 测试数据冲突

---

## 📚 文档贡献

文档同样重要！如果你发现文档有误或不够清晰：

1. 修改对应的Markdown文件
2. 提交PR
3. 在PR中说明改进的内容

---

## 🔍 Code Review

所有PR都会经过代码审查，审查重点：

- 代码质量和规范性
- 功能完整性
- 错误处理
- 性能影响
- 安全性
- 文档完整性

---

## 💬 交流

- 通过Issues讨论问题
- 提PR前可先创建Issue讨论方案
- 保持友好和尊重

---

## 🌟 贡献者

感谢所有贡献者！

<!-- 
贡献者列表会自动更新
-->

---

**感谢你的贡献！** ❤️
