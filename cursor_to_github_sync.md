# Cursor 对话自动同步到 GitHub 指南

## 方法一：使用Python脚本自动导出并推送

### 1. 设置项目结构
```
my-cursor-chats/
├── scripts/
│   ├── export_chats.py
│   └── sync_to_github.py
├── chats/
│   └── exported/
├── README.md
└── .gitignore
```

### 2. 创建导出脚本 (export_chats.py)

```python
import os
import sqlite3
import json
import datetime
from pathlib import Path

class CursorChatExporter:
    def __init__(self):
        # 根据操作系统设置路径
        if os.name == 'nt':  # Windows
            self.cursor_path = os.path.expanduser("~/AppData/Roaming/Cursor/User/workspaceStorage")
        elif os.name == 'posix':  # macOS/Linux
            if os.path.exists(os.path.expanduser("~/Library/Application Support/Cursor")):
                # macOS
                self.cursor_path = os.path.expanduser("~/Library/Application Support/Cursor/User/workspaceStorage")
            else:
                # Linux
                self.cursor_path = os.path.expanduser("~/.config/Cursor/User/workspaceStorage")
    
    def export_all_chats(self, output_dir):
        """导出所有工作区的对话"""
        os.makedirs(output_dir, exist_ok=True)
        
        for workspace_dir in os.listdir(self.cursor_path):
            workspace_path = os.path.join(self.cursor_path, workspace_dir)
            db_path = os.path.join(workspace_path, "state.vscdb")
            
            if os.path.exists(db_path):
                self.export_workspace_chats(db_path, output_dir, workspace_dir)
    
    def export_workspace_chats(self, db_path, output_dir, workspace_id):
        """导出单个工作区的对话"""
        try:
            conn = sqlite3.connect(db_path)
            cursor = conn.cursor()
            
            # 查询聊天数据
            cursor.execute("""
                SELECT key, value FROM ItemTable 
                WHERE key IN ('aiService.prompts', 'workbench.panel.aichat.view.aichat.chatdata')
            """)
            
            results = cursor.fetchall()
            
            for key, value in results:
                if value:
                    chat_data = json.loads(value)
                    self.save_chat_markdown(chat_data, output_dir, workspace_id, key)
            
            conn.close()
        except Exception as e:
            print(f"Error processing {db_path}: {e}")
    
    def save_chat_markdown(self, chat_data, output_dir, workspace_id, data_type):
        """将对话保存为Markdown格式"""
        timestamp = datetime.datetime.now().strftime("%Y%m%d_%H%M%S")
        filename = f"{workspace_id}_{data_type}_{timestamp}.md"
        filepath = os.path.join(output_dir, filename)
        
        with open(filepath, 'w', encoding='utf-8') as f:
            f.write(f"# Cursor 对话记录\n\n")
            f.write(f"**工作区ID:** {workspace_id}\n")
            f.write(f"**数据类型:** {data_type}\n")
            f.write(f"**导出时间:** {datetime.datetime.now().strftime('%Y-%m-%d %H:%M:%S')}\n\n")
            
            if isinstance(chat_data, list):
                for i, chat in enumerate(chat_data):
                    f.write(f"## 对话 {i+1}\n\n")
                    f.write(f"```json\n{json.dumps(chat, indent=2, ensure_ascii=False)}\n```\n\n")
            else:
                f.write(f"```json\n{json.dumps(chat_data, indent=2, ensure_ascii=False)}\n```\n\n")

if __name__ == "__main__":
    exporter = CursorChatExporter()
    exporter.export_all_chats("./chats/exported")
```

### 3. 创建GitHub同步脚本 (sync_to_github.py)

```python
import os
import subprocess
import datetime

def sync_to_github():
    """同步到GitHub"""
    try:
        # 添加所有文件
        subprocess.run(['git', 'add', '.'], check=True)
        
        # 提交更改
        commit_message = f"Update Cursor chats - {datetime.datetime.now().strftime('%Y-%m-%d %H:%M:%S')}"
        subprocess.run(['git', 'commit', '-m', commit_message], check=True)
        
        # 推送到GitHub
        subprocess.run(['git', 'push', 'origin', 'main'], check=True)
        
        print("✅ 成功同步到GitHub")
        
    except subprocess.CalledProcessError as e:
        print(f"❌ Git操作失败: {e}")

if __name__ == "__main__":
    # 首先导出对话
    from export_chats import CursorChatExporter
    
    exporter = CursorChatExporter()
    exporter.export_all_chats("./chats/exported")
    
    # 然后同步到GitHub
    sync_to_github()
```

### 4. 创建定时任务脚本

**Windows (PowerShell):**
```powershell
# cursor_sync_scheduler.ps1
cd "C:\path\to\your\cursor-chats"
python scripts\sync_to_github.py
```

**macOS/Linux (Bash):**
```bash
#!/bin/bash
# cursor_sync_scheduler.sh
cd /path/to/your/cursor-chats
python3 scripts/sync_to_github.py
```

### 5. 设置定时任务

**Windows (Task Scheduler):**
- 打开任务计划程序
- 创建基本任务
- 设置触发器（每天、每周等）
- 设置操作为运行PowerShell脚本

**macOS/Linux (Cron):**
```bash
# 编辑crontab
crontab -e

# 添加定时任务（每天23:00执行）
0 23 * * * /path/to/cursor_sync_scheduler.sh
```

## 方法二：使用GitHub Actions自动化

### 创建GitHub Actions工作流

```yaml
# .github/workflows/sync-cursor-chats.yml
name: Sync Cursor Chats

on:
  workflow_dispatch:  # 手动触发
  schedule:
    - cron: '0 23 * * *'  # 每天23:00执行

jobs:
  sync-chats:
    runs-on: ubuntu-latest
    
    steps:
    - name: Checkout repository
      uses: actions/checkout@v3
    
    - name: Set up Python
      uses: actions/setup-python@v3
      with:
        python-version: '3.9'
    
    - name: Install dependencies
      run: |
        pip install requests sqlite3
    
    - name: Download and process cursor data
      run: |
        # 这里可以添加从远程服务器下载Cursor数据的逻辑
        python scripts/export_chats.py
    
    - name: Commit and push changes
      run: |
        git config --local user.email "action@github.com"
        git config --local user.name "GitHub Action"
        git add .
        git commit -m "Auto-sync cursor chats $(date)" || exit 0
        git push
```

## 方法三：使用扩展程序配合Git

### 1. 安装SpecStory扩展
```bash
# 在Cursor中安装
# 命令面板: Extensions: Install Extensions
# 搜索: SpecStory
```

### 2. 配置自动保存到Git仓库
```bash
# 在项目根目录创建cursor-chats文件夹
mkdir cursor-chats
cd cursor-chats
git init
git remote add origin https://github.com/yourusername/cursor-chat-history.git
```

### 3. 创建自动提交脚本
```bash
#!/bin/bash
# auto_commit_chats.sh

# 使用SpecStory导出对话后自动提交
cd /path/to/your/cursor-chats
git add .
git commit -m "Update chats: $(date)"
git push origin main
```

## 最佳实践建议

### 1. 文件组织结构
```
cursor-chat-history/
├── chats/
│   ├── 2024/
│   │   ├── 01-January/
│   │   ├── 02-February/
│   │   └── ...
├── scripts/
├── README.md
└── .gitignore
```

### 2. .gitignore 设置
```gitignore
# 忽略敏感信息
*.log
*.tmp
.env
.DS_Store

# 忽略过大的文件
*.db
*.vscdb
```

### 3. 隐私和安全考虑
- 检查导出的对话中是否包含敏感信息
- 考虑使用私有仓库
- 定期清理旧的对话记录
- 避免上传API密钥或密码

## 总结

通过以上方法，您可以：
1. ✅ 自动导出Cursor对话记录
2. ✅ 定期同步到GitHub
3. ✅ 保持版本控制
4. ✅ 在任何设备上访问历史记录

选择最适合您工作流程的方法，开始将您的Cursor询问记录同步到GitHub吧！