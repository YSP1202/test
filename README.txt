SHUANGNA 静态网站模板
1. 解压后双击 index.html 本地预览，assets 文件夹须与它同级。
2. 使用 VS Code 编辑 index.html 中的文字和样式；替换 assets 中同名 JPG 即可更新照片。
3. Cloudflare Pages：创建 Pages 项目，选择直接上传静态资源，上传本目录内容（index.html 必须在根目录），部署后在自定义域中添加 shuangna.net。不要提前删除现有 DNS 记录。
4. GitHub Pages：上传本目录内容到仓库根目录，在 Settings > Pages 选择 Deploy from a branch，选择 main / root。
5. 此版本为静态站点，没有后台登录、在线上传或数据库。新增文章需修改 HTML 后重新部署。照片与随笔均为示例。
