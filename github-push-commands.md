# 推送代码到 GitHub 的命令

## 当前状态
- Git 仓库已初始化
- 代码已提交到本地仓库
- 远程仓库已配置

## 推送命令

### 方法1：直接推送（如果网络正常）
```bash
git push -u origin main
```

### 方法2：使用 SSH（推荐）
1. 生成 SSH 密钥（如果还没有）：
   ```bash
   ssh-keygen -t ed25519 -C "wangshuai575@163.com"
   ```

2. 启动 ssh-agent：
   ```bash
   eval "$(ssh-agent -s)"
   ```

3. 添加 SSH 密钥：
   ```bash
   ssh-add ~/.ssh/id_ed25519
   ```

4. 复制公钥到剪贴板：
   ```bash
   clip < ~/.ssh/id_ed25519.pub
   ```

5. 在 GitHub 上添加 SSH 密钥：
   - 打开 GitHub Settings
   - 点击 "SSH and GPG keys"
   - 点击 "New SSH key"
   - 粘贴公钥

6. 更改远程仓库为 SSH：
   ```bash
   git remote set-url origin git@github.com:wangshuai5759/wuxianyijin-calculator.git
   ```

7. 推送代码：
   ```bash
   git push -u origin main
   ```

### 方法3：如果有代理
```bash
git config --global http.proxy http://127.0.0.1:7890
git config --global https.proxy https://127.0.0.1:7890
git push -u origin main
```

### 验证推送是否成功
推送成功后，访问：https://github.com/wangshuai5759/wuxianyijin-calculator