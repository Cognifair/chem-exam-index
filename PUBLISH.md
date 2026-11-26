# 发布步骤

```powershell
cd C:\Users\Onoya\MinerU\exports\chem-publish
git init -b main
git add -A
git commit -m "化学索引 v1：1171 题 / 93 考点"
gh repo create chem-exam-index --public --source . --remote origin --push --description "高考化学 5 年真题卡引用索引"
git tag v1; git push origin v1
```

验证：

```powershell
Invoke-WebRequest "https://cdn.jsdelivr.net/gh/Cognifair/chem-exam-index@v1/points.json" -UseBasicParsing | Select-Object StatusCode, @{n='KB';e={[int]($_.RawContentLength/1024)}}
```

期望 200 且为 JSON。仓库必须 public，否则 CDN 拉不到。
