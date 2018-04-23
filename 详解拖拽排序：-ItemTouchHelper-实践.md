## ItemTouchHelper.Callback
和 ViewDragHelper 类似，ItemTouchHelper 也有一个 Callback，我们自定义一个 ItemTouchHelperCallback：
```java
public class ItemTouchHelperCallback extends ItemTouchHelper.Callback {

    @Override
    public int getMovementFlags(RecyclerView recyclerView, RecyclerView.ViewHolder viewHolder) {
        // 允许上下拖拽
        int dragFlags = ItemTouchHelper.UP | ItemTouchHelper.DOWN;
        // 禁止左右拖拽
        int swipeFlags = 0;
        return makeMovementFlags(dragFlags, swipeFlags);
    }

    @Override
    public boolean onMove(RecyclerView recyclerView, RecyclerView.ViewHolder viewHolder, RecyclerView.ViewHolder target) {
        return true;
    }

    @Override
    public void onSwiped(RecyclerView.ViewHolder viewHolder, int direction) {

    }

    @Override
    public boolean isLongPressDragEnabled() {
        //禁止长按触发拖拽
        return false;
    }
}
```
### 这几个方法都很好理解：

* getMovementFlags - 确定 i## tem 是否可上下左右拖动，我们这里只允许上下拖动
* onMove - 上下拖动 item 到另一个位置的回调
* onSwiped - 左右拖动 item 的回调，这里不需要实现
* isLongPressDragEnabled - 长按 item 是否会触发可拖动，默认返回 true，这里不需要

### attachToRecyclerView 需要将 ItemTouchHelper 和 RecyclerView 绑定：

```java
mItemTouchHelper = new ItemTouchHelper(new ItemTouchHelperCallback());
mItemTouchHelper.attachToRecyclerView(mRecyclerView);
```
这样，我们的 item 就已经支持上下拖动了，但是要如何触发拖动以及交换Item位置呢？

## OnItemSortListener

ItemTouchHelper 触发拖动的两种方法：
1. 长按
1. 调用 startDrag 方法

交换Item位置的处理者：
* ItemTouchHelper 负责单个 item 的操作。
* RecyclerView 的 Adapter 负责 Item 的位置交换操作，调用notifyItemMoved 方法交换 item 位置。

所以我们创建一个可以监听开始拖拽及位置交换的监听器：

```java
/**
 * 拖拽排序监听器
 */
public interface OnItemSortListener {

    void onStartDrags(RecyclerView.ViewHolder viewHolder);

    void onItemMove(int fromPosition, int toPosition);
}
```
这个监听器由 Activity 实现:

```java
@Override
public void onStartDrags(RecyclerView.ViewHolder viewHolder) {
    mItemTouchHelper.startDrag(viewHolder);
}

@Override
public void onItemMove(int fromPosition, int toPosition) {
    Collections.swap(mList, fromPosition, toPosition);
    mAdapter.notifyItemMoved(fromPosition, toPosition);
}

```
这两个方法在哪里调用？

### 调用 OnItemSortListener
触发拖动的当然是排序按键。将 ItemTouchHelper 传给 Adapter，然后给排序按键设置触摸事件：
```java
viewHolder.vSort.setOnTouchListener(new View.OnTouchListener() {
    @Override
    public boolean onTouch(View view, MotionEvent motionEvent) {
        if (isEdit && mRightOpenItem != null) {
            mRightOpenItem.openLeft();
        } else {
            mOnItemSortListener.onStartDrags(viewHolder);
        }
        return false;
    }
});

```
至于位置交换，不要忘了 ItemTouchHelper.Callback 里有个 onMove 方法。创建 ItemTouchHelperCallback 时，将 OnItemSortListener 传入，然后在 onMove 里加一句代码：
```java
@Override
public boolean onMove(RecyclerView recyclerView, RecyclerView.ViewHolder viewHolder, RecyclerView.ViewHolder target) {
    mOnItemSortListener.onItemMove(viewHolder.getAdapterPosition(), target.getAdapterPosition());
    return true;
}
```
job done