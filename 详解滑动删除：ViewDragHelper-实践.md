在 iOS 的设置里面，有一种编辑的效果，进入编辑状态后，列表左边推出圆形的删除按钮，点击后再出现右边确认删除按钮，相当于给用户二次确认。看下在 Android 上如何实现。

## 先看如何布局 DragSortItemLayout

```xml
<DragSortItemLayout...>

    <!--右侧删除按键-->
    <view.../>

    <!--内容区域-->
    <view.../>

    <!--左侧预删除按键-->
    <view.../>

    <!--排序按键-->
    <view.../>

    <!--遮罩层-->
    <view.../>

</DragSortItemLayout>
```
我们自定义了一个 DragSortItemLayout 继承 FrameLayout。可以看出，这个控件由左中右上下五部分组成，
对应的，我在 DragSortItemLayout 里创建了以下成员变量：

```java
private View mContentView;  //内容部分
private View mLeftView;     //左边预删除按键
private View mRightView;    //右边删除按键
private int mWidth;         //内容部分宽度
private int mHeight;        //内容部分高度
private int mLeftWidth;     //左边部分宽度
private int mRightWidth;    //右边部分宽度获取控件及宽高
private View mSortView;     //排序按键
private int mSortWidth;     //排序按键宽度
```
处于编辑状态时，才会显示编辑按键（即删除按钮和排序按钮）。


当 View 中所有的child view 均被映射成 xml 后，会触发 onFinishInflate 方法，当 view 的大小发生变化时，会触发 onSizeChanged 方法，所以我们可以这样赋值:

```java
@Override
protected void onFinishInflate() {
    super.onFinishInflate();
    mRightView = getChildAt(0);
    mContentView = getChildAt(1);
    mLeftView = getChildAt(2);
    mSortView = getChildAt(3);
}

@Override
protected void onSizeChanged(int w, int h, int oldw, int oldh) {
    super.onSizeChanged(w, h, oldw, oldh);
      mWidth = w;
    mHeight = h;
    mRightWidth = mRightView.getMeasuredWidth();
    mLeftWidth = mLeftView.getMeasuredWidth();
    mSortWidth = mSortView.getMeasuredWidth();
```

### **摆放Item位置**
获取到Item和宽高，我们就可以摆放它们的位置了。我们知道，View 是通过 onLayout 方法来摆放Item位置的。这里有两种摆放方式，编辑状态和非编辑状态，代码如下：

```java
@Override
protected void onLayout(boolean changed, int left, int top, int right, int bottom) {
    super.onLayout(changed, left, top, right, bottom);
    //判断是否为编辑模式,摆放每个子View的位置
    mRightView.layout(mWidth - mRightWidth, 0, mWidth, mHeight);
    mSortView.layout(mWidth - mSortWidth, 0, mWidth, mHeight);
    if (isEdit) {
        mContentView.layout(mLeftWidth, 0, mWidth, mHeight);
        mLeftView.layout(0, 0, mLeftWidth, mHeight);
        mSortView.setVisibility(VISIBLE);
    } else {
        mContentView.layout(0, 0, mWidth, mHeight);
        mLeftView.layout(-mLeftWidth, 0, 0, mHeight);
        mSortView.setVisibility(INVISIBLE);
    }
}
```

### 缩短 mContentView 宽度

在 ViewDragHelper.Callback 中，onViewPositionChanged 方法负责监听控件的位置变化。我们在这里判断，当左侧完全展开时，缩短 mContentView 的宽度：

```java
@Override
public void onViewPositionChanged(View changedView, int left, int top, int dx, int dy) {
    if (changedView == mContentView) {
        mLeftView.offsetLeftAndRight(dx);
        mSortView.offsetLeftAndRight(dx);
    }
    invalidate();
    //左侧展开时，修改 mContentView 宽度
    if (left == mLeftWidth) {
        mContentView.layout(mLeftWidth, 0, mWidth, mHeight);
        mSortView.layout(mWidth - mSortWidth, 0, mWidth, mHeight);
        mSortView.setVisibility(VISIBLE);
    }
}
```

### 复原 mContentView 宽度
当结束编辑状态时，就将控件的宽度复原。我们需要先将宽度复原，再让它滑动到关闭的状态。这里会有两种情况，左边展开关闭和右边展开关闭。关闭时会调用 close() 方法，我们在这里做处理：

```java
public void close() {
    if (mOnStateChangeListener != null) {
        mOnStateChangeListener.onClose(this);
    }
    //将 mContentView 宽度复原
    if (mContentView.getLeft() > 0) {
        //左边展开复原
        mContentView.layout(mLeftWidth, 0, mWidth + mLeftWidth, mHeight);
        mLeftView.layout(0, 0, mLeftWidth, mHeight);
    } else {
        //右边展开复原
        mContentView.layout(-mRightWidth, 0, mWidth - mRightWidth, mHeight);
        mLeftView.layout(-mLeftWidth - mRightWidth, 0, -mRightWidth, mHeight);
    }
    mSortView.setVisibility(INVISIBLE);
    //滑动到关闭位置
    mDragHelper.smoothSlideViewTo(mContentView, 0, 0);
    invalidate();
}
```

## 再看如何滑动 ViewDragHelper

### **滑动效果**
滑动效果，我交给了 ViewDragHelper 处理。要使用 ViewDragHelper ，需要实现一个 ViewDragHelper.Callback，这是一个抽象类，我们这里只关注它的三个方法：

```java
//返回值决定 child 是否可拖拽
public boolean tryCaptureView(View child, int pointerId)
//限定移动范围，返回值为对应控件的左边位置
public int clampViewPositionHorizontal(View child, int left, int dx)
//当 changedView 发生移动时的回调（可以用来更新其他子 View 的位置）
public void onViewPositionChanged(View changedView, int left, int top, int dx, int dy)
```

我实现的 Callback 代码如下：

```java
ViewDragHelper.Callback mCallback = new ViewDragHelper.Callback() {

    @Override
    public boolean tryCaptureView(View child, int pointerId) {
        return false;
    }

    @Override
    public int clampViewPositionHorizontal(View child, int left, int dx) {
        if (child == mContentView) {
            if (left < -mRightWidth) {
                left = -mRightWidth;
            } else if (left > mLeftWidth) {
                left = mLeftWidth;
            }
        } else if (child == mRightView) {
            if (left < mWidth - mRightWidth) {
                left = mWidth - mRightWidth;
            } else if (left > mWidth) {
                left = mWidth;
            }
        } else if (child == mLeftView) {
            if (left < mWidth - mRightWidth) {
                left = mWidth - mRightWidth;
            } else if (left > -mLeftWidth) {
                left = 0 - mLeftWidth;
            }
        }
        return left;
    }

    @Override
    public void onViewPositionChanged(View changedView, int left, int top, int dx, int dy) {
        if (changedView == mContentView) {
            mRightView.offsetLeftAndRight(dx);
            mLeftView.offsetLeftAndRight(dx);
        } else if (changedView == mRightView) {
            mContentView.offsetLeftAndRight(dx);
            mLeftView.offsetLeftAndRight(dx);
        } else if (changedView == mLeftView) {
            mContentView.offsetLeftAndRight(dx);
            mRightView.offsetLeftAndRight(dx);
        }
        invalidate();
    }
};

mDragHelper = ViewDragHelper.create(this, mCallback);
```

实现滑动还需要重写 computeScroll 方法：

```java
@Override
public void computeScroll() {
    super.computeScroll();
    if (mDragHelper.continueSettling(true)) {
        ViewCompat.postInvalidateOnAnimation(this);
    }
}
```

### **三种状态**
我们这个控件存在三种状态，分别是左边展开，右边展开，还有关闭。
相应的，我们定义三个方法，用于滑动到不同的状态：

```java
/**
 * 展开左侧
 */
public void openLeft() {
    if (mOnStateChangeListener != null) {
        mOnStateChangeListener.onLeftOpen(this);
    }
    mDragHelper.smoothSlideViewTo(mContentView, mLeftWidth, 0);
    invalidate();
}

/**
 * 展开右侧
 */
public void openRight() {
    if (mOnStateChangeListener != null) {
        mOnStateChangeListener.onRightOpen(this);
    }
    mDragHelper.smoothSlideViewTo(mContentView, -mRightWidth, 0);
    invalidate();
}

/**
 * 关闭
 */
public void close() {
    if (mOnStateChangeListener != null) {
        mOnStateChangeListener.onClose(this);
    }
    mDragHelper.smoothSlideViewTo(mContentView, 0, 0);
    invalidate();
}
```
mOnStateChangeListener 是一个监听器，会在 DragSortItemLayout 状态改变的时候调用。我在回调方法里保存了当前向右展开的 DragSortItemLayout。
到这里，DragSortItemLayout 就完成了。

### **DragSortListAdapter**
接下来看下适配器 DragSortListAdapter。

### **item 布局**
item 的 xml 文件里面，最外层用我们的 DragSortItemLayout 包裹，然后里面的三个子布局，按顺序，对应我们左中右三个部分。

### **切换编辑模式**
这里需要定义一个 DragSortItemLayout 的集合 allItems，在 onBindViewHolder 的时候将布局添加进去。然后我们定义两个公开方法，用于切换所有 item 的状态，在切换编辑模式的时候调用：

```java
/**
 * 关闭所有 item
 */
public void closeAll() {
    for (DragSortItemLayout layout : allItems) {
        layout.close();
    }
}

/**
 * 将所有 item 的左侧展开
 */
public void openLeftAll() {
    for (DragSortItemLayout layout : allItems) {
        layout.openLeft();
    }
}
```
### **DragSortListLayout**
当列表有某一项是右边展开了，我希望在滑动列表的时候能将它关闭，变回向左展开的状态，所以我自定义了一个 RecyclerView。
可以重写了 onTouchEvent 方法，实现上面说的效果：

```java
@Override
public boolean onTouchEvent(MotionEvent e) {
    switch (e.getAction()) {
        case MotionEvent.ACTION_DOWN:
            if (getAdapter() instanceof EditAdapter) {
                rightOpenItem = ((EditAdapter) getAdapter()).getRightOpenItem();
            }
            if (EditAdapter.isEdit && rightOpenItem != null) {
                rightOpenItem.openLeft();
            }
    }
    return super.onTouchEvent(e);
}
```
当滑动列表的时候，先判断是否有右侧展开项，有的话就将它变回左侧展开。

job done




