# Nexus Blog

这是一个基于 Django 开发的现代化个人博客系统，支持多标签、富文本编辑及完整的内容管理功能。

## 快速运行

1. **安装项目依赖**
   ```bash
   pip install -r requirements.txt
   ```

2. **配置环境变量**
   在项目根目录下创建 `.env` 配置文件，并配置以下环境变量：
   ```env
   SECRET_KEY=your_secret_key_here
   DEBUG=True
   EMAIL_BACKEND=django.core.mail.backends.console.EmailBackend
   EMAIL_HOST=smtp.example.com
   EMAIL_HOST_USER=user@example.com
   DEFAULT_FROM_EMAIL=user@example.com
   EMAIL_HOST_PASSWORD=your_password
   EMAIL_USE_TLS=True
   EMAIL_PORT=587
   ```

3. **初始化数据库与迁移**
   ```bash
   python bootstrap.py migrate
   ```

4. **创建管理员账户**
   ```bash
   python bootstrap.py createsuperuser
   ```

5. **启动本地开发服务器**
   ```bash
   python bootstrap.py runserver
   ```
