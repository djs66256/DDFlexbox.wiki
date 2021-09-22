# 代码模板

强烈建议使用代码模板创建拥有 Flexbox 能力的 View。

# 协议与定义

所有支持 Flexbox 的 View 或者 Node 都必须实现`FlexboxView`协议。

而 View 为了支持计算 size 和其他布局系统，则需要额外实现两个方法。

```swift
class FlexboxSuperview : UIView, FlexboxView {
    // flexbox 必须通过 newFlexbox() 进行创建
    lazy final var flexbox: Flexbox = newFlexbox()
    
    override func layoutSubviews() {
        super.layoutSubviews()
        
        // 必须在 layout 中进行更新布局，此时会重新构建 view tree，然后更新布局
        flexbox.layoutSubviews()
    }
    
    // 以下2个方法是为了支持计算size和兼容其他布局系统
    override func sizeThatFits(_ size: CGSize) -> CGSize {
        return flexbox.sizeThatFits(size)
    }
    
    override var intrinsicContentSize: CGSize {
        return flexbox.intrinsicContentSize
    }
    
    // 所有 flexbox 信息定义必须放到这个方法中
    func updateFlexboxLayout() {
        flexbox.row.setup { (b) in
            // ...
        }
    }
}
```

# 布局更新

当布局发生变更的时候，我们需要如何更新布局呢？

和手动布局一样，通过`setNeedsLayout`，DDFlexbox 同样也提供了对应的方法：

```swift
func setNeedsUpdateFlexboxLayout()
func updateFlexboxLayoutIfNeeded()
```

比如更新数据源的时候需要：

```swift
var model: DynamicTableCellModel? {
    didSet {
        self.setNeedsUpdateFlexboxLayout()
    }
}
```

# 动态布局

使用 DDFlexbox 来写动态布局会非常方便。

```swift
flexbox.row.padding(10).alignItems(.center).setup({ (b) in
    if model?.image != nil {
        b.bindView(myImageView).width(40).height(40)
        b.blocker(width: 10)
    }
    
    b.column.flexGrow(1).flexShrink(1).setup { (b) in
        if model?.title != nil {
            b.bindView(myTextLabel)
        }
        if model?.detailText != nil {
            b.bindView(myDetailTextLabel)
        }
    }
})
```

在逻辑中的节点会加入 node tree，同样 view 也会加入到对应位置，如果不在逻辑中的节点，则不会加入 node tree，同时 view 也会被移除出 view tree。

当然，这里提供了一些更为简单的方法来做同样的事情：

```swift
flexbox.row.padding(10).alignItems(.center).setup({ (b) in
    b.ifExists(model?.image)?.bindView(myImageView).width(40).height(40)
    b.ifExists(model?.image)?.blocker(width: 10)
    b.column.flexGrow(1).flexShrink(1).setup { (b) in
        b.ifExists(model?.title)?.bindView(myTextLabel)
        b.ifExists(model?.detailText)?.bindView(myDetailTextLabel)
    }
})
```

# 动画

要构建动画其实也非常简单，总体和 AutoLayout 是一样的思路。比如

```swift
UIView.animate(withDuration: 0.3) {
    // 布局变更后，需要触发更新
    self.animtionView.setNeedsUpdateFlexboxLayout()
    // 强制更新布局，此时会自动触发动画效果
    self.animtionView.layoutIfNeeded()
}
```

# 组合复用

当一个视图过于复杂的时候，我们需要对其进行拆分。一般来说我们不建议使用继承来实现 view 的复用，推荐使用组合来复用 view。

这里提供一个关联不同 FlexboxView 对象的方式，此时的 view 不一定需要是视图类型，也可以是节点类型。

```swift
func connect(_ view: FlexboxView) -> FlexboxStyles
```

```swift
    func updateFlexboxLayout() {
        flexbox.row.padding(10).setup({ (b) in
            b.bindView(avatarView).height(30).width(30)
            b.column.marginLeft(10).flexShrink(1).flexGrow(1).setup { (b) in
                // ....
                b.bindView(textLabel).marginBottom(5)
                b.connect(picsNode)
                b.blocker(height: 10)
                b.connect(cardView)
            }
        })
    }
```

# 节点定义

我们可以定义一个视图，同样我们可以定义一个节点，对节点进行复用。

```swift
class TableLikeNode: FlexboxView {
    lazy final var flexbox: Flexbox = newFlexbox()

    // Define views...
    
    func updateFlexboxLayout() {
        flexbox.row.padding(10).alignItems(.center).setup({ (b) in
            b.bindView(myImageView).width(40).height(40)
            b.blocker(width: 10)
            b.column.flexGrow(1).flexShrink(1).setup { (b) in
                b.bindView(myTextLabel)
                b.bindView(myDetailTextLabel)
            }
        })
    }
}
```

# 布局系统间的兼容

DDFlexbox 与 AutoLayout 是相互兼容的，可以相互组合使用。比如：

1. Flexbox 中嵌入 AutoLayout view：

```swift
func updateFlexboxLayout() {
    flexbox.row.padding(10).setup { (b) in
        b.bindView(imageView).width(40).height(40)
        b.blocker(width: 10)
        b.bindView(autoLayoutView).flexGrow(1).flexShrink(1)
    }
}
```

2. AutoLayout 中嵌入 Flexbox：

```swift
imageView.snp.makeConstraints { (m) in
    m.left.equalToSuperview().inset(10)
    m.top.lessThanOrEqualToSuperview().inset(10)
    m.bottom.greaterThanOrEqualToSuperview().inset(10)
    m.width.equalTo(40)
    m.height.equalTo(40)
}
flexboxView.snp.makeConstraints { (m) in
    m.left.equalTo(imageView.snp.right).offset(10)
    m.right.top.bottom.equalToSuperview().inset(10)
}
```
