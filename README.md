# KSTORE BUSINESS PRO V1.0
只读网页；需要现有 Supabase 项目和第5步 RLS 策略。
1. 编辑 config.json，填写 Project URL 和 publishable key（或 legacy anon key）。绝不使用 secret/service_role key 或数据库密码。
2. 将 index.html、config.json、README.md 上传至 GitHub 私人仓库根目录。
3. Vercel 导入仓库，Framework Preset 选 Other，不设置构建命令，输出目录使用默认根目录。
4. 通过 HTTPS 部署地址登录，核对销售金额和未授权账号/匿名访问。确认 app_admins 仅包含授权用户。
默认销售期间 2026-11-27—2026-12-03；检查日 2026-12-04。库存、往来仅显示该日快照。任务显示当前记录而非历史时点。日期筛选最长366天。数据读取时间不代表业务更新日期。依赖联网加载 Supabase JS CDN。网页不含经营数据、不含密码。尚未实现写入、导入、备份、多人权限、邮件和AI。部署与真实登录未测试。
