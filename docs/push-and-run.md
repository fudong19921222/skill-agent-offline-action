# Push And Run

```bash
git init
git add .
git commit -m "Add Skill_Agent offline packaging workflow"
git branch -M main
git remote add origin git@github.com:<your-org>/<your-repo>.git
git push -u origin main
```

然后在 GitHub 页面中进入 `Actions`，手动运行 `Repackage Skill_Agent Offline`。

如果你只想打包 x86_64 内网服务器，`target_arch` 选择 `amd64` 即可。
