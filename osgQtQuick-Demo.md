# Demo: Integrating OpenSceneGraph with Qt Quick

## Translations

**English** | [Русский](osgQtQuick-Demo-Russian)

## Screen shot

![osgQtQuick:screen](http://git.podsvirov.pro/?p=osg/osgqtquick.git;a=blob_plain;f=screen.png;h=de5783018a44d40ebad8f65b402c1f42f282be30;hb=HEAD)

## Code fragment (QML)
```
import QtQuick 2.1
import QtQuick.Controls 1.0
import osgQtQuick 1.0

...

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

...
```

## Download

* Source code
[osgqtquick-d835c61.tar.gz](http://git.podsvirov.pro/?p=osg/osgqtquick.git;a=snapshot;h=d835c61f8970d95552a1fc23e8d0f81f28010c1c;sf=tgz)

* Or you can try to get the code via git:

  `git clone git://podsvirov.pro/osg/osgqtquick.git`

## Dependencies

For this demo, I used:
* Qt 5.1
* OpenSceneGraph 3.2.0

## Meet osgQtQuick 2.0!

More [there](osgQtQuick-2.0).