使用Universe Configure接口，可以只通过字典来快速地构造配置界面，不需要手动构造ui。

## 简介

Universe Configure接口模板项由一个字典构成，每一个键值对可以渲染为界面上的一个组件。此接口可以自动读取和保存配置文件中的值。每个键值对中，键为组件的名称，可以存储到配置文件中。值为这个组件的配置。如果组件超出窗口，那么会自动显示一个滚动条。例如在以下的示例中，这个模板包含了两个组件，分别名为 `view1`和 `view2`：

```python
{
    'view1': {
        # ...
    },
    'view2': {
        # ...
    }
}
```

以下为应用内建的配置组件，您也可以通过插件添加您自定义的配置组件，详见文档[提供功能](https://github.com/HelloWRC/W-DesktopCountdown/wiki/%E6%8F%90%E4%BE%9B%E5%8A%9F%E8%83%BD)。

| 组件名称               | 组件id            | 返回数值类型 | 预览                                                                                                          |
| ---------------------- | ----------------- | ------------ | ------------------------------------------------------------------------------------------------------------- |
| [标签](#标签)             | wdcd.label        | -            | ![image](https://user-images.githubusercontent.com/55006226/185778259-6778a921-2b12-48fc-bcc4-40173af2c7ad.png) |
| [分割线](#分割线)         | wdcd.line         | -            | ![image](https://user-images.githubusercontent.com/55006226/185778272-156e0161-80ec-4fca-a0fe-ea8848d4bbe8.png) |
| [复选框](#复选框)         | wdcd.check_box    | bool         | ![image](https://user-images.githubusercontent.com/55006226/185778286-ced9e817-a1a9-4adf-9d8e-2e6cb7bb6daa.png) |
| [单行文本框](#单行文本框) | wdcd.line_edit    | str          | ![image](https://user-images.githubusercontent.com/55006226/185778322-1b3d1381-e4ae-4fcf-b8c3-5ab21f6ce894.png) |
| [数值框](#数值框)         | wdcd.spin_box     | int / float  | ![image](https://user-images.githubusercontent.com/55006226/185778352-b14027f1-aa4d-4dab-900b-3460c8d945e6.png) |
| [下拉框](#下拉框)         | wdcd.combo_box    | int          | ![image](https://user-images.githubusercontent.com/55006226/185778374-1a59d28c-2781-408a-9ff5-769b3f5358ab.png) |
| [选色器](#选色器)         | wdcd.color_picker | str          | ![image](https://user-images.githubusercontent.com/55006226/185778388-35956ba2-6d0a-45c0-9a28-9e217325fa6f.png) |
| [富文本编辑](#富文本编辑) | wdcd.rich_edit    | str          | ![image](https://user-images.githubusercontent.com/55006226/187061838-e91991a3-5d30-4610-af5c-d2fc8602dcfb.png) |
| [文件选择器](#文件选择器) | wdcd.file_dialog  | str          | ![image](https://user-images.githubusercontent.com/55006226/187061922-01522aa2-1e8f-4f19-a8cb-3821aad9431a.png) |

在一个配置单元中，`view`元素为要使用的组件的id。例如：

```python
{
    'view': 'wdcd.label',
    # ...
}
```

对于可以存储数值的组件，还需要包括一个描述默认值的元素 `default`。例如：

```python
{
    'view': 'wdcd.check_box',
    'default': True
}
```

以下为一个模板示例：

```python
{
    'label': {
        'view': 'wdcd.label',
        'text': 'Hello world!'
    },
    'line': {
        'view': 'wdcd.line'
    },
    'checkbox': {
        'view': 'wdcd.check_box',
        'name': '这是一个复选框',
        'default': True,
        'description': '这是一个复选框'
    },
    'line_edit': {
        'view': 'wdcd.line_edit',
        'name': '这是一个单行文本框',
        'default': '欸嘿~',
        'placeholder': 'ehe',
        'description': '在这里随便输入点啥……'
    },
    'int': {
        'view': 'wdcd.spin_box',
        'type': 'int',
        'name': '这是一个整数',
        'default': 0,
        'min': 0,
        'max': 10,
        # 可选选项
        'description': '在这里输入一个整数',
        'step': 1,
        'prefix': '',
        'suffix': ''
    },
    'float': {
        'view': 'wdcd.spin_box',
        'type': 'float',
        'name': '这是一个浮点数',
        'default': 11.4514,
        'min': 0,
        'max': 100,
        # 可选选项
        'description': '在这里输入一个浮点数',
        'step': 0.1,
        'prefix': '',
        'suffix': ''
    },
    'combo_box': {
        'view': 'wdcd.combo_box',
        'name': '这是一个下拉框',
        'items': [
            'venti', 'kazuha', 'xiao', 'heizou'
        ],
        'default': 0,  # 索引值
        # 可选选项
        'description': '在这里选择一个颜色'
    },
    'color1': {
        'view': 'wdcd.color_picker',
        'name': '这是一个颜色',
        'default': '#45b5a8',
        # 可选选项
        'description': '在这里选择一个颜色'
    },
    'color2': {
        'view': 'wdcd.color_picker',
        'name': '这是一个颜色',
        'default': '#c84232',
        # 可选选项
        'description': '在这里选择一个颜色'
    }
}
```

最终的显示效果：

![image](https://user-images.githubusercontent.com/55006226/185778521-331717c7-556c-4c2b-bb17-2b871a363808.png)

以下是各个组件的详细说明。

## 标签

id：`wdcd.label`

这个配置组件会显示一个文本。

| 配置项目   | 元素名 | 类型 | 是否必填 | 默认值  | 描述  | 示例 |
| --- | --- | --- | ---| --- | --- | --- |
| 文本       | `text`       | `str` | **是** | -         | 要显示的文本。                                         | `'Hello world!'` |
| 自动换行   | `word_warp`  | `bool` | 否           | `False` | 如果是，那么在一行中无法完全显示的内容会换行到下一行。 | `True`           |
| 是否可选择 | `selectable` | `bool` | 否           | `False` | 如果为是，那么文本可以被用户选中并复制。               | `True`           |

示例：

```python
{
    'view': 'wdcd.label',
    'text': 'Hello world!',
    'word_warp': True,
    'selectable': True
}
```

显示出来的标签是会自动换行且可以被选中的。

![image](https://user-images.githubusercontent.com/55006226/185778259-6778a921-2b12-48fc-bcc4-40173af2c7ad.png)

## 分割线

id：`wdcd.line`

这个配置组件会显示一条分割线。

示例：

```python
{
    'view': 'wdcd.line'
}
```

会显示出一条分割线。

![image](https://user-images.githubusercontent.com/55006226/185778272-156e0161-80ec-4fca-a0fe-ea8848d4bbe8.png)

## 复选框

id：`wdcd.check_box`

数据类型：`bool`

这个配置组件会显示一个复选框。这个复选框可以在勾选和未勾选两种状态切换。

| 配置项目   | 元素名 | 类型 | 是否必填 | 默认值  | 描述  | 示例 |
| --- | --- | --- | ---| --- | --- | --- |
| _默认值_ | `default`     | `bool` | **是** | -      | 参数的默认值。                   | `True`             |
| 显示名     | `name`        | `str` | **是** | -      | 这个组件在界面上显示的文字       | `'这是一个复选框'` |
| 描述       | `description` | `str` | 否           | 无     | 鼠标悬停在组件上时显示的提示文本 | `'这是一个复选框'` |

示例：

```python
{
    'view': 'wdcd.check_box',
    'name': '这是一个复选框',
    'default': True,
    'description': '这是一个复选框'
}
```

![image](https://user-images.githubusercontent.com/55006226/185779501-21bb42f0-e327-429b-85b0-258c789d1241.png)

## 单行文本框

id：`wdcd.line_edit`

这个配置组件会显示一个单行文本框，可以进行简单的纯文本编辑。

| 配置项目   | 元素名 | 类型 | 是否必填 | 默认值  | 描述  | 示例 |
| --- | --- | --- | ---| --- | --- | --- |
| *默认值* | `default`     | `str` | **是** | -      | 参数的默认值                     | `'欸嘿~'`                  |
| 显示名     | `name`        | `str` | **是** | -      | 这个组件在界面上显示的文字       | `'这是一个单行文本框'`     |
| 描述       | `description` | `str` | 否           | 无     | 鼠标悬停在组件上时显示的提示文本 | `'在这里随便输入点啥……'` |
| 占位文字   | `placeholder` | `str` | 否           | 无     | 在文本框没有文本时显示的展位文字 | `'ehe'`                    |

示例：

```python
{
    'view': 'wdcd.line_edit',
    'name': '这是一个单行文本框',
    'default': '欸嘿~',
    'placeholder': 'ehe',
    'description': '在这里随便输入点啥……'
}
```

![image](https://user-images.githubusercontent.com/55006226/185780556-3923a066-4299-46d6-8b65-27812a3156eb.png)

## 数值框

id：`wdcd.spin_box`

这个配置组件会显示一个可以调节数值的数值框。

| 配置项目   | 元素名 | 类型 | 是否必填 | 默认值  | 描述  | 示例 |
| --- | --- | --- | ---| --- | --- | --- |
| *默认值* | `default`     | `int` | **是** | -      | 参数的默认值                                     | `0`                    |
| 显示名     | `name`        | `str` | **是** | -      | 这个组件在界面上显示的文字                       | `'这是一个整数'`       |
| 类型       | `type`        | `str` | **是** | -      | 显示的数值类型。可选项为 `'int'`和 `'float'` | `'int'`                |
| 最小值     | `min`         | `int` | **是** | -      | 数值框数字调整的最小值                           | `0`                    |
| 最大值     | `max`         | `int` | **是** | -      | 数值框数字调整的最大值                           | `10`                   |
| 描述       | `description` | `str` | 否           | 无     | 鼠标悬停在组件上时的提示文本                     | `'在这里输入一个整数'` |
| 调整步数   | `step`        | `int` | 否           | `1`  | 通过箭头/鼠标滚轮调整时的步数大小                | `1`                    |
| 前缀       | `prefix`      | `str` | 否           | 无     | 数值框的前缀，会在数字前面显示                   | `'+'`                  |
| 后缀       | `suffix`      | `str` | 否           | 无     | 数值框的后缀，会在数字后面显示                   | `'℃'`                 |

示例：

```python
{
    'view': 'wdcd.spin_box',
    'type': 'int',
    'name': '这是一个整数',
    'default': 0,
    'min': 0,
    'max': 10,
    # 可选选项
    'description': '在这里输入一个整数',
    'step': 1,
    'prefix': '',
    'suffix': ''
}
```

![image](https://user-images.githubusercontent.com/55006226/185780592-ab386906-d121-4c0e-8c5b-340aac930c26.png)

## 下拉框

id：`wdcd.combo_box`

这个配置组件会显示一个下拉框。在存储数值时，会存储下拉框选中项目的索引而不是文本。

| 配置项目   | 元素名 | 类型 | 是否必填 | 默认值  | 描述  | 示例 |
| --- | --- | --- | ---| --- | --- | --- |
| *默认值* | `default`     | `int` | **是** | -      | 参数的默认值<br />**（注意：这里应是对应选项的索引而不是文本）** | `0`                                     |
| 显示名     | `name`        | `str` | **是** | -      | 这个组件在界面上显示的文字                                             | `'这是一个单行文本框'`                  |
| 内容       | `items`       | `list[str]` | **是** | -      | 下拉框中要选择的内容                                                   | `['venti', 'kazuha', 'xiao', 'heizou']` |
| 描述       | `description` | `str` | 否           | 无     | 鼠标悬停在组件上时显示的提示文本                                       | `'在这里选择一个元素'`                  |

示例：

```python
{
    'view': 'wdcd.combo_box',
    'name': '这是一个下拉框',
    'items': [
        'venti', 'kazuha', 'xiao', 'heizou'
    ],
    'default': 0,  # 索引值
    # 可选选项
    'description': '在这里选择一个元素'
}
```

![image](https://user-images.githubusercontent.com/55006226/185780567-aafbdc49-fe0c-4d99-b6bc-8670287b2628.png)

![image](https://user-images.githubusercontent.com/55006226/185780574-79a26086-a369-4acb-a00e-1f7153eb7398.png)

## 选色器

id：`wdcd.color_picker`

这个配置组件会显示一个选色按钮。在存储数值时，会存储选中颜色的HEX值。

| 配置项目   | 元素名 | 类型 | 是否必填 | 默认值  | 描述  | 示例 |
| --- | --- | --- | ---| --- | --- | --- |
| *默认值* | `default`     | `str` | **是** | -      | 参数的默认值                     | `'#45b5a8'`            |
| 显示名     | `name`        | `str` | **是** | -      | 这个组件在界面上显示的文字       | `'这是一个颜色'`       |
| 描述       | `description` | `str` | 否           | 无     | 鼠标悬停在组件上时显示的提示文本 | `'在这里选择一个颜色'` |

示例：

```python
{
    'view': 'wdcd.color_picker',
    'name': '这是一个颜色',
    'default': '#45b5a8',  # 索引值
    # 可选选项
    'description': '在这里选择一个颜色'
}
```

![image](https://user-images.githubusercontent.com/55006226/185780608-ca715698-9ce7-4fbf-8262-8330c8dddbe0.png)

![image](https://user-images.githubusercontent.com/55006226/185780619-ae3e95d3-ecba-46c4-9cae-ea866214c8cb.png)

## 富文本编辑

id：`wdcd.rich_edit`

与[单行文本框](#单行文本框)类似，此组件会显示一个文本框，和一个用于打开富文本编辑器的按钮。富文本会被以html格式存储。

| 配置项目   | 元素名 | 类型 | 是否必填 | 默认值  | 描述  | 示例 |
| --- | --- | --- | ---| --- | --- | --- |
| *默认值* | `default`     | `str` | **是** | -      | 参数的默认值                                         | `'欸嘿~'`                           |
| 显示名     | `name`        | `str` | **是** | -      | 这个组件在界面上显示的文字                           | `'这是一个单行文本框'`              |
| 描述       | `description` | `str` | 否           | 无     | 鼠标悬停在组件上时显示的提示文本                     | `'在这里随便输入点啥……'`          |
| 占位文字   | `placeholder` | `str` | 否           | 无     | 在文本框没有文本时显示的展位文字                     | `'ehe'`                             |
| 占位符     | `formats`     | `dict` | 否           | 无     | 这个文本框要填写的占位符字典，可以在编辑时快速插入。 | `{'%a': '占位符1','%b': '占位符2'}` |

占位符字典的键未要插入的占位符（如 `%a`），值是这个占位符的描述。

示例：

```python
{
    'view': 'wdcd.rich_edit',
    'name': '这是一个富文本编辑器',
    'default': '欸嘿~',
    'placeholder': 'ehe',
    'description': '在这里随便输入点啥……',
    'formats': {
        '%a': '占位符1',
        '%b': '占位符2'
    }
}
```

![image](https://user-images.githubusercontent.com/55006226/187061838-e91991a3-5d30-4610-af5c-d2fc8602dcfb.png)

![image](https://user-images.githubusercontent.com/55006226/187061874-36a8418b-31e5-41e3-a3ea-0ad86d2739b5.png)

## 文件选择器

id：`wdcd.file_dialog`

可以在一个窗口中选择文件路径，会返回文件路径url字符串。

| 配置项目   | 元素名 | 类型 | 是否必填 | 默认值  | 描述  | 示例 |
| --- | --- | --- | ---| --- | --- | --- |
| *默认值* | `default`     | `str` | **是**                         | -       | 参数的默认值                                                                                                                         | `'C:/Windows/explorer.exe'` |
| 显示名     | `name`        | `str` | **是**                         | -       | 这个组件在界面上显示的文字                                                                                                           | `'这是一个文件选择器'`      |
| 选取类型   | `sel_type`    | `int` | **是**                         | -       | 要选择的类型。`0`代表文件，`1`代表目录                                                                                           | `0`                         |
| 打开模式   | `open_mode`   | `int` | **是（仅当选取类型为文件时）** | -       | 选取框的工作模式。`0`代表打开，`1`代表保存。保存模式下不支持选择目录。                                                           | `0`                         |
| 文件筛选器 | `file_types`  | `str` | **是（仅当选取类型为文件时）** | -       | 要显示的文件类型列表，在选取目录时不可用。关于文件筛选器的填写方法，详见[此处](https://doc.qt.io/qt-5/qfiledialog.html#getOpenFileName) | `'可执行文件 (*.exe)'`      |
| 初始路径   | `start_dir`   | `str` | 否                                   | `'.'` | 选取框打开时显示的文件夹。                                                                                                           | `'C:/Windows/'`             |
| 描述       | `description` | `str` | 否                                   | 无      | 鼠标悬停在组件上时显示的提示文本                                                                                                     | `'请选择一个文件'`          |

示例：

```python
{
    'view': 'wdcd.file_dialog',
    'name': '选择一个文件',
    'default': 'C:/Windows/explorer.exe',
    'sel_type': 1,
    'open_mode': 0,
    'file_types': '可执行文件 (*.exe)',
    'start_dir': 'C:/Windows',
    'description': '请选择一个文件'
}
```

![image](https://user-images.githubusercontent.com/55006226/187061922-01522aa2-1e8f-4f19-a8cb-3821aad9431a.png)

![image](https://user-images.githubusercontent.com/55006226/187062000-1913afec-aae8-4306-8710-93217731f12f.png)
