## template 模板引擎与路径设置

作为一个 Web 框架，Django 需要一个方便的方式来生成动态的 HTML。最常见的方法依赖于模板。模板包含所需的 HTML 输出的静态部分以及一些特殊的语法描述如何插入动态内容。

Django 框架后端默认支持自生内置的一套模板系统 DTL(Django Template Language) 和 有名的 Jinja2 模板系统。当然，也可以从第三方模块中之前其他模板系统。如果没有特殊要求，建议使用 Django 自带的 DTL 模板系统，这也是 django 1.8 之前唯一的内置选项。

## 设置 templates 目录
> * (1) 在 project 下创建 templates
> * (2) 修改 settings.py  新增搜索 templates 目录

settings.py:
```
TEMPLATES = [
    {
        'BACKEND': 'django.template.backends.django.DjangoTemplates',
        'DIRS': [BASE_DIR+"/templates"],
        'APP_DIRS': True,
        'OPTIONS': {
            'context_processors': [
                'django.template.context_processors.debug',
                'django.template.context_processors.request',
                'django.contrib.auth.context_processors.auth',
                'django.contrib.messages.context_processors.messages',
            ],
        },
    },
]
```

> * BACKEND: 模板引擎类的 python 路径，内置的模板引擎分别有'django.template.backends.django.DjangoTemplates'和'django.template.backends.jinja2.Jinja2'
> * DIRS: 模板引擎搜索模板的路径，如上，默认搜索 project 目录下的 templates 目录
> * APP_DIRS: 告诉模板引擎是否搜索 app 目录下的 templates 目录。默认为 true，即是默认搜索 app 目录下的 templates 目录