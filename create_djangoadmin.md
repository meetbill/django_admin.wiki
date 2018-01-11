## 1 创建 djangoadmin
```
## 安装
pip install django==1.11
## 创建项目
django-admin startproject djangoadmin
cd djangoadmin/

## 设置权限
vim djangoadmin/settings.py 设置 ALLOWED_HOSTS = ["*"]

## 创建应用
python manage.py startapp auth
   更新 auth 应用中 urls.py,views.py
   在 djangoadmin 添加 static 和templates 目录
   
   更新 djangoadmin 应用中 urls.py
   更新 djangoadmin 应用中 settints.py
	TEMPLATES
	STATICFILES_DIRS
	LOGIN_URL

// 初始化表
python manage.py makemigrations
python manage.py migrate
// 创建管理用户	
python manage.py createsuperuser
(admin qwer1234)

python manage.py runserver 0.0.0.0:8888
```
## 2 其他配置
### 2.1 时区和语言设置

setting.py
> * LANGUAGE_CODE = 'zh-Hans'
> * TIME_ZONE = 'Asia/Shanghai'
