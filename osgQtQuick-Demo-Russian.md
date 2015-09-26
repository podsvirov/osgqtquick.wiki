# Демонстрация: Интеграция OpenSceneGraph с Qt Quick

## Переводы

[English](../osgQtQuick-Demo) | **Русский**

## Снимок экрана

![Первый скрин](http://git.podsvirov.pro/?p=osg/osgqtquick.git;a=blob_plain;f=screen.png;h=de5783018a44d40ebad8f65b402c1f42f282be30;hb=HEAD.png)

## Фрагмент кода: qml

    import QtQuick 2.1
    import QtQuick.Controls 1.0
    import osgQtQuick 1.0
    …
    OSGNodeFile {
        id: cessnaNode
        source: "cessnafire.osg"
    }
    
    OSGViewport {
       id: fullview
       anchors.fill: parent
       sceneData: cessnaNode
       color: "transparent"
       opacity: 0.999
       mode: OSGViewport.Buffer
    }
    …

# Скачать

Исходный код в формате: [tar.gz](http://git.podsvirov.pro/?p=osg/osgqtquick.git;a=snapshot;h=d835c61f8970d95552a1fc23e8d0f81f28010c1c;sf=tgz).

Или Вы можете попробовать получить код через git:

    git clone git://podsvirov.pro/osg/osgqtquick.git

# Зависимости

Для этой демонстрации я использовал:
* Qt 5.1
* OpenSceneGraph 3.2.0

# Встречайте osgQtQuick 2.0

Подробнее [здесь](wiki/osgQtQuick-2.0-Russian).