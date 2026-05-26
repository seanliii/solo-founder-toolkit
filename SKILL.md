# Solo Founder AI Toolkit 复刻方法

## 人群
独立开发者、Solo Founder、想用AI工具替代团队但不知道选什么工具的人。

## 效果
输入你的业务场景 → 勾选工具 → 秒算月成本+节省时间+等效团队人数。帮你在5分钟内确定AI工具栈。

## 复刻步骤

### Step 1：创建项目目录
```bash
mkdir -p solo-founder-toolkit && cd solo-founder-toolkit
```

### Step 2：获取源码
```bash
curl -sL "https://raw.githubusercontent.com/seanliii/solo-founder-toolkit/main/index.html" -o index.html
```
成功标准：`ls index.html` 存在，约 7.5KB

### Step 3：本地验证
```bash
python3 -m http.server 8080
# 浏览器打开 http://localhost:8080
# 能看到暗色主题工具选择页面 = 成功
```

### Step 4：部署到 GitHub Pages
```bash
# 替换 <你的GitHub用户名> 和 <你的token>
GITHUB_USER="<你的GitHub用户名>"
GITHUB_TOKEN="<你的GitHub token>"
REPO_NAME="solo-founder-toolkit"

# 创建 repo
curl -s -X POST "https://api.github.com/user/repos" \
  -H "Authorization: token $GITHUB_TOKEN" \
  -d "{\"name\":\"$REPO_NAME\",\"public\":true}"

# 推送
git init && git add -A && git commit -m "deploy"
git branch -M main
git remote add origin "https://$GITHUB_USER:$GITHUB_TOKEN@github.com/$GITHUB_USER/$REPO_NAME.git"
git push -u origin main --force

# 启用 Pages
curl -s -X POST "https://api.github.com/repos/$GITHUB_USER/$REPO_NAME/pages" \
  -H "Authorization: token $GITHUB_TOKEN" \
  -H "Accept: application/vnd.github.v3+json" \
  -d '{"source":{"branch":"main","path":"/"}}'
```
成功标准：`https://<你的用户名>.github.io/solo-founder-toolkit/` 能访问

### Step 5：自定义工具数据
打开 index.html，找到 `const tools = [...]` 数组，按格式添加/修改工具卡片：
```javascript
{name:"工具名", price:月费数字, cat:"分类", scene:"适用场景", roi:1-5, hours:节省小时数}
```

## 踩坑记录
| 问题 | 解决 |
|------|------|
| GitHub Pages 404 | 确认分支是 main 不是 master，确认启用了 Pages |
| 样式错乱 | 确保 viewport meta 标签存在 |
| 计算不生效 | 检查 JS 是否在 tools 数组后面 |

## 成品链接
https://seanliii.github.io/solo-founder-toolkit/

## 源码
https://github.com/seanliii/solo-founder-toolkit
