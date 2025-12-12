# 推送代码到 GitHub 详细步骤

## 方式一：使用 SSH（推荐）

### 1. 生成 SSH 密钥
打开命令行，执行：
```bash
ssh-keygen -t ed25519 -C "wangshuai575@163.com"
```

接下来会提示：
- Enter file in which to save the key: 直接按 Enter（使用默认路径）
- Enter passphrase: 可以设置密码，也可以直接按 Enter（不设置密码）

### 2. 启动 SSH 代理
```bash
eval "$(ssh-agent -s)"
```

### 3. 添加 SSH 密钥到代理
```bash
ssh-add ~/.ssh/id_ed25519
```

### 4. 复制公钥
Windows 用户：
```bash
clip < ~/.ssh/id_ed25519.pub
```
这会将公钥复制到剪贴板

### 5. 在 GitHub 添加 SSH 密钥
1. 打开 GitHub，点击右上角头像
2. 点击 "Settings"
3. 在左侧菜单点击 "SSH and GPG keys"
4. 点击 "New SSH key"
5. Title: 输入 "我的电脑" 或其他标识名称
6. Key: 粘贴刚才复制的公钥（以 ssh-ed25519 开头）
7. 点击 "Add SSH key"

### 6. 更改 Git 远程仓库为 SSH
```bash
git remote set-url origin git@github.com:wangshuai5759/wuxianyijin-calculator.git
```

### 7. 推送代码到 GitHub
```bash
git push -u origin main
```

## 方式二：使用 HTTPS（如果不想配置 SSH）

如果你能直接访问 GitHub，可以尝试：
```bash
git push -u origin main
```

如果遇到认证问题，可能需要使用 GitHub Personal Access Token：

1. 访问 https://github.com/settings/tokens
2. 点击 "Generate new token"
3. 选择权限：勾选 "repo"
4. 生成 token 并复制
5. 在推送时使用 token 作为密码

## 验证推送成功

推送成功后，你应该能看到类似输出：
```
Enumerating objects: 7, done.
Counting objects: 100% (7/7), done.
...
To github.com:wangshuai5759/wuxianyijin-calculator.git
 * [new branch]      main -> main
```

然后访问 https://github.com/wangshuai5759/wuxianyijin-calculator 查看你的代码！

## 如果仍有问题

如果推送失败，可能是因为：
1. 网络问题（需要代理）
2. GitHub 访问限制
3. 防火墙设置

可以尝试：
- 使用 VPN 或代理
- 联系网络管理员
- 或告诉我具体的错误信息，我会帮你解决