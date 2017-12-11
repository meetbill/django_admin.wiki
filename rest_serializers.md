<!-- vim-markdown-toc GFM -->
* [1 序列化](#1-序列化)
    * [1.1 安装基本环境](#11-安装基本环境)
    * [1.2 开始 创建测试环境](#12-开始-创建测试环境)
    * [1.3 创建 Model 模块](#13-创建-model-模块)
    * [1.4 创建序列化器类](#14-创建序列化器类)
    * [1.5 使用序列化器类](#15-使用序列化器类)
    * [1.6 使用模型序列化--建议](#16-使用模型序列化--建议)
    * [1.7 使用我们定义的可序列化对象编写正常的 django View](#17-使用我们定义的可序列化对象编写正常的-django-view)

<!-- vim-markdown-toc -->

## 1 序列化

### 1.1 安装基本环境

pip install django
pip install djangorestframework
pip install pygments  # We'll be using this for the code highlighting

### 1.2 开始 创建测试环境

创建一个 django 工程
```
django-admin.py startproject tutorial
```
在工程中创建一个 app
```
python manage.py startapp snippets
```
在 tutorial/settings.py 文件中修改：声明 app （自己创建的 app 和 rest_framework）
```
INSTALLED_APPS = (
    ...
    'rest_framework',
    'snippets.apps.SnippetsConfig',
)
```
### 1.3 创建 Model 模块

修改 snippets/models.py 文件：
```
from django.db import models
from pygments.lexers import get_all_lexers
from pygments.styles import get_all_styles

LEXERS = [item for item in get_all_lexers() if item[1]]
LANGUAGE_CHOICES = sorted([(item[1][0], item[0]) for item in LEXERS])
STYLE_CHOICES = sorted((item, item) for item in get_all_styles())


class Snippet(models.Model):
    created = models.DateTimeField(auto_now_add=True)
    title = models.CharField(max_length=100, blank=True, default='')
    code = models.TextField()
    linenos = models.BooleanField(default=False)
    language = models.CharField(choices=LANGUAGE_CHOICES, default='python', max_length=100)
    style = models.CharField(choices=STYLE_CHOICES, default='friendly', max_length=100)

    class Meta:
        ordering = ('created',)
```
将创建的 Model 建立相应的 db 表，更新数据库：

```
python manage.py makemigrations snippets
python manage.py migrate
```
### 1.4 创建序列化器类

snippets app 目录下创建 serializers.py:
```
from rest_framework import serializers
from snippets.models import Snippet, LANGUAGE_CHOICES, STYLE_CHOICES


class SnippetSerializer(serializers.Serializer):
    id = serializers.IntegerField(read_only=True)
    title = serializers.CharField(required=False, allow_blank=True, max_length=100)
    code = serializers.CharField(style={'base_template': 'textarea.html'})
    linenos = serializers.BooleanField(required=False)
    language = serializers.ChoiceField(choices=LANGUAGE_CHOICES, default='python')
    style = serializers.ChoiceField(choices=STYLE_CHOICES, default='friendly')

    def create(self, validated_data):
        """
        Create and return a new `Snippet` instance, given the validated data.
        """
        return Snippet.objects.create(**validated_data)

    def update(self, instance, validated_data):
        """
        Update and return an existing `Snippet` instance, given the validated data.
        """
        instance.title = validated_data.get('title', instance.title)
        instance.code = validated_data.get('code', instance.code)
        instance.linenos = validated_data.get('linenos', instance.linenos)
        instance.language = validated_data.get('language', instance.language)
        instance.style = validated_data.get('style', instance.style)
        instance.save()
        return instance
```
### 1.5 使用序列化器类

开启 shell
```
python manage.py shell
```

创建 model 对象，保存到数据库中：
```
from snippets.models import Snippet
from snippets.serializers import SnippetSerializer
from rest_framework.renderers import JSONRenderer
from rest_framework.parsers import JSONParser

snippet = Snippet(code='foo = "bar"\n')
snippet.save()

snippet = Snippet(code='print "hello, world"\n')
snippet.save()
```
序列化对象：将 model 对象转化为 python 基本数据类型
```
serializer = SnippetSerializer(snippet)
serializer.data
# {'title': '', 'id': 3, 'code': 'create by new\n', 'style': 'friendly', 'language': 'python', 'linenos': False}
```
将 python 基本数据，渲染成 json
```
content = JSONRenderer().render(serializer.data)
content
# b'{"id":3,"title":"","code":"create by new\\n","linenos":false,"language":"python","style":"friendly"}'
```
反序列化 json-》object
```
from django.utils.six import BytesIO

stream = BytesIO(content)
data = JSONParser().parse(stream)
```
将一个反序列化出来的 object 存到数据库中：
```
serializer = SnippetSerializer(data=data) # data 是 json->object 转化出来的 object
serializer.is_valid()
# True
serializer.validated_data
# OrderedDict([('title', ''), ('code', 'print "hello, world"\n'), ('linenos', False), ('language', 'python'), ('style', 'friendly')])
serializer.save()
# <Snippet: Snippet object>
查询一组数据：

serializer = SnippetSerializer(Snippet.objects.all(), many=True)
serializer.data
# [OrderedDict([('id', 1), ('title', u''), ('code', u'foo = "bar"\n'), ('linenos', False), ('langua......
```
### 1.6 使用模型序列化--建议

将原来的 snippets/serializers.py 文件内容替换为：
```
from rest_framework import serializers
from snippets.models import Snippet, LANGUAGE_CHOICES, STYLE_CHOICES

class SnippetSerializer(serializers.ModelSerializer):
    class Meta:
        model = Snippet
        fields = ('id', 'title', 'code', 'linenos', 'language', 'style')
```
使用这个的一个好处是，可以直接看到 serializer 实例的 属性 by printing its representation：
```
python manage.py shell


from snippets.serializers import SnippetSerializer
serializer = SnippetSerializer()
print(repr(serializer))
# SnippetSerializer():
#    id = IntegerField(label='ID', read_only=True)
#    title = CharField(allow_blank=True, max_length=100, required=False)
#    code = CharField(style={'base_template': 'textarea.html'})
#    linenos = BooleanField(required=False)
#    language = ChoiceField(choices=[('Clipper', 'FoxPro'), ('Cucumber', 'Gherkin'), ('RobotFramework', 'RobotFramework'), ('abap', 'ABAP'), ('ada', 'Ada')...
#    style = ChoiceField(choices=[('autumn', 'autumn'), ('borland', 'borland'), ('bw', 'bw'), ('colorful', 'colorful')...
```
需要注意的是 ModelSerializer 类没有做什么特殊的处理，他只是一个 Serializer 类的简化：

> * An automatically determined set of fields.
> * Simple default implementations for the create() and update() methods.

### 1.7 使用我们定义的可序列化对象编写正常的 django View

下面的例子不使用 rest-framework 的特性，按照 django 的方法来建立 view

创建一个 HttpResponse 的子类，用来将 data-》 json
snippets/views.py:

```
from django.http import HttpResponse
from django.views.decorators.csrf import csrf_exempt
from rest_framework.renderers import JSONRenderer
from rest_framework.parsers import JSONParser
from snippets.models import Snippet
from snippets.serializers import SnippetSerializer

class JSONResponse(HttpResponse):
    """
    An HttpResponse that renders its content into JSON.
    """
    def __init__(self, data, **kwargs):
        content = JSONRenderer().render(data)
        kwargs['content_type'] = 'application/json'
        super(JSONResponse, self).__init__(content, **kwargs)

```
api: 获取已存在的 snippets ，或者创建新的 snippets
```
@csrf_exempt
def snippet_list(request):
    """
    List all code snippets, or create a new snippet.
    """
    if request.method == 'GET':
        snippets = Snippet.objects.all()
        serializer = SnippetSerializer(snippets, many=True)
        return JSONResponse(serializer.data)

    elif request.method == 'POST':
        data = JSONParser().parse(request)
        serializer = SnippetSerializer(data=data)
        if serializer.is_valid():
            serializer.save()
            return JSONResponse(serializer.data, status=201)
        return JSONResponse(serializer.errors, status=400)
```
csrf_exempt 表示 POST 不需要 CSRF token，通常我们不会这样做，rest-framework 中对于这个有更好的解决方案，这里只是一个简单的例子。

api：获取一个独立的 snippets，用于 retrieve, update or delete
```
@csrf_exempt
def snippet_detail(request, pk):
    """
    Retrieve, update or delete a code snippet.
    """
    try:
        snippet = Snippet.objects.get(pk=pk)
    except Snippet.DoesNotExist:
        return HttpResponse(status=404)

    if request.method == 'GET':
        serializer = SnippetSerializer(snippet)
        return JSONResponse(serializer.data)

    elif request.method == 'PUT':
        data = JSONParser().parse(request)
        serializer = SnippetSerializer(snippet, data=data)
        if serializer.is_valid():
            serializer.save()
            return JSONResponse(serializer.data)
        return JSONResponse(serializer.errors, status=400)

    elif request.method == 'DELETE':
        snippet.delete()
        return HttpResponse(status=204)
```
声明上面的 view snippets/urls.py： ( wire these views up)
```
from django.conf.urls import url
from snippets import views

urlpatterns = [
    url(r'^snippets/$', views.snippet_list),
    url(r'^snippets/(?P<pk>[0-9]+)/$', views.snippet_detail),
]
声明 url (wire up the root urlconf) tutorial/urls.py:

from django.conf.urls import url, include

urlpatterns = [
    url(r'^', include('snippets.urls')),
]

```
