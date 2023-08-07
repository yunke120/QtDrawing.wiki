## 1 说明
该软件主要使用了QT的QGraphics框架，包括QGraphicsView（视图）、QGraphicsScene（场景）和QGraphicsObject（继承于QGraphicsItem和QObject），实现基本的绘图软件的框架。

## 2 构建目录

| 文件夹       | 说明       |
|-----------|----------|
| bin       | 目标文件生成目录 |
| items     | 图元代码     |
| views     | 视图代码     |
| scenes    | 场景代码     |
| Resources | 资源文件夹    |

其中`items/`中的图元继承关系为
```mermaid
%%{init: {"flowchart": {"htmlLabels": false}} }%%
flowchart TD
	A(QGraphicsObject)
	B(MBaseObject)
  B --> A
	
	MEllipseObject --> B  
	MLineObject --> B  
	MRectObject --> B  
	MTextObject --> B  
```

`views`中的`QGraphicsBaseView`继承于`QGraphicsView`
`scenes`中的`QGraphicsBaseScene`继承于`QGraphicsScene`
## 代码说明
在类`CircuitBaseObject`中主要继承了以下虚函数，实现了图元的快捷键操作、鼠标悬浮变色、绘制外接虚线框等。

```
    virtual void hoverEnterEvent(QGraphicsSceneHoverEvent *event) override;
    virtual void hoverLeaveEvent(QGraphicsSceneHoverEvent *event) override;
    virtual void keyPressEvent(QKeyEvent *event) override;
    virtual void keyReleaseEvent(QKeyEvent *event) override;
    virtual void mousePressEvent(QGraphicsSceneMouseEvent *event) override;
    virtual void mouseMoveEvent(QGraphicsSceneMouseEvent *event) override;
    virtual void mouseReleaseEvent(QGraphicsSceneMouseEvent *event) override;
```
其他图元则分别实现了以下两个虚函数实现图元的绘制

```
    QRectF boundingRect() const;
    void paint(QPainter *painter, const QStyleOptionGraphicsItem *option, QWidget *widget);
```
在类`QGraphicsBaseScene`中通过重写以下虚函数实现背景网格线的绘制以及事件的传递
```c++
    void drawBackground(QPainter *painter, const QRectF &rect);
    void mouseMoveEvent(QGraphicsSceneMouseEvent *mouseEvent);
    void mousePressEvent(QGraphicsSceneMouseEvent *mouseEvent);
    void mouseReleaseEvent(QGraphicsSceneMouseEvent *mouseEvent);
```
在类`QGraphicsBaseView`中通过重写以下虚函数实现视图的移动，放缩，绘制十字线，右键菜单(保留)等功能
```c++
    virtual void mouseMoveEvent(QMouseEvent *event);
    virtual void mousePressEvent(QMouseEvent *event);
    virtual void mouseReleaseEvent(QMouseEvent *event);
    virtual void wheelEvent(QWheelEvent *event);
    virtual void enterEvent(QEvent *event);
    virtual void leaveEvent(QEvent *event);
```
在`MainWindow`中添加了菜单栏，实现了图纸的创建，保存、打开、导出等功能
相关XML的使用可参考以下文章[QT之XML解析SAX](http://t.csdn.cn/Fijbd)和[QT之XML解析DOM](http://t.csdn.cn/1GO4Y)。




