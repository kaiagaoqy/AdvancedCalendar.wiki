## UICollectionView
```swift
public var registeredCells = [String]() // [identifiers]
public var registeredSupplementaryClasses = [String: String]()   // [kind of supplementary view:identifiers]
```
### Register cells to reuse collection cells
Prior to calling the `dequeueReusableCell(withReuseIdentifier:for:)` method of the collection view, we should register cells to tell the collection view how to create a new cell of the given type.

If a cell of the specified type is **not*** currently in a reuse queue, the collection view will use the provided information to **create a new cell** object automatically.

If you previously registered a class or nib file with **the same reuse identifier**, the class you specify in the cell Class parameter **replaces the old entry**. 

>当 dequeueReuseableCellWithReuseIdentifirer:forIndexPath: 被调用的时候，你将获得一个被重用的 cell，如果此时没有可用的 cell，系统会帮你创建一个。

We can register cells through two ways: UINib and class
```swift
registerClass:forCellWithReuserIdentifier:
registerNib:forCellWithReuseIdentifer:
```

```swift

    public override func register(_ nib: UINib?, forCellWithReuseIdentifier identifier: String) {
        super.register(nib, forCellWithReuseIdentifier: identifier)
        registeredCells.append(identifier)
    }

    public override func register(_ cellClass: AnyClass?, forCellWithReuseIdentifier identifier: String) {
        super.register(cellClass, forCellWithReuseIdentifier: identifier)
        registeredCells.append(identifier)
    }
```
### Reuse supplementary views
Registers a class for use in creating supplementary views for the collection view.

The same as the cells, we should register those views to reuse

```swift
func register(
    _ viewClass: [AnyClass],
    forSupplementaryViewOfKind elementKind: [String],
    withReuseIdentifier identifier: [String]
)
```
- Parameters
 1. viewClass: The class/nib to use for the supplementary view.
 2. elementKind: The kind of supplementary view to create. This value is defined by the layout object. This parameter must not be nil.
 3. identifier: The reuse identifier to associate with the specified class. This parameter must not be nil and must not be an empty string.


In our code, we call the register function as below:
```swift
 public func registerSupplimentaryViews(_ viewClasses: [UICollectionReusableView.Type]) {
        viewClasses.forEach {
            self.register($0, forSupplementaryViewOfKind: $0.className, withReuseIdentifier: $0.className)
        }
    }
```

Here, 

1. `Array.forEach` equals `for I in Array`
2. `$0` replaces the name and call of the first argument in a closure


## Base Week View
This weekview conforms to two delegates, we will talk about them step by step
```swift
extension JZBaseWeekView: UICollectionViewDelegate, UICollectionViewDelegateFlowLayout
```



### UICollectionViewDelegate

`UICollectionView` inherits `UIScrollView`，so protocol `UICollectionViewDelegate` also inherits protocol `UIScrollViewDelegate。

#### **Important features of** `UIScrollView`

  1. `contentSize` 用来标识 UIScrollView 的滚动范围；
  2. `contentOffset` 用来设置视图原点与可视区域左上角的距离；
  3. `contentInset` 可用通过 UIEdgeInsetMake(10,10,10,10) 的方法设置一个内边框，这个值可以是负的，能使视图超出可视的滚动范围。

我们可以通过 setContentOffset:animated: 将视图滚动到某一个位置，也可以使用 scrollRectToVisible:animated: 将某块 rect 滚动到可视区域内（如果已经可见则不会滚动）。

#### **Important features of** `UIScrollViewDelegate`

#####  1. `scrollViewDidScroll:`：
在任何 contentOffset 发生改变的时刻调用。可以用来自定义一个下拉刷新控件。
#####  2. `scrollViewWillBeginDragging:`：
在 scrollView 被拖拽的时候调用。可以在此时暂停一些复杂操作以保证滑动的流畅性。
```swift
open func scrollViewWillBeginDragging(_ scrollView: UIScrollView) {
        // Only check when scroll direction is nil to ensure the direction for this scroll before it ends
        // Because if swipe again before scroll ends, this method will be called again but the direction should be the same
        if self.scrollDirection != nil { return }
        // Warning: scrollViewWillBeginDragging contentOffset value might be incorrect, 0.5 or 1 pixel difference, ignored for now
        self.scrollDirection = self.getBeginDraggingScrollDirection()
        // deceleration rate should be normal in vertical scroll
        scrollView.decelerationRate = self.scrollDirection!.direction == .horizontal ? .fast : .normal
    }
```
- `decelerationRate`: A floating-point value that determines the rate of deceleration after the user lifts their finger.


#####  3. `scrollViewWillEndDragging:withVelocity:targetContentOffset:`：
在用户结束拖拽并抬起手指后调用。第二个参数表示结束拖动时的速度。第三个参数表示最终结束滚动时的 contentOffset 值，这里是一个 CGPoint 的指针，我们可以让其指向一个新的 CGPoint 以自由控制最终的 contentOffset 大小。除了让我们改变最终停止的位置，这个方法还可以使我们能够对要展示区域的数据提前进行准备。
##### 4. `scrollViewShouldScrollToTop:`：
在用户点击状态栏的时候回调，返回 YES 允许 scrollView 滚动到顶端。
#####  5. `scrollViewDidScrollToTop:`：
在点击顶部状态栏并且滚动到顶端后回调。
#####  6. `scrollViewDidEndDecelerating:`：
在结束减速动画的时候调用。可以用来继续之前暂停的复杂操作。
 {

    /// Get scrolling direction when first time start beginning dragging until scrolling ends
    internal func getBeginDraggingScrollDirection() -> ScrollDirection {
        let velocity = self.collectionView.panGestureRecognizer.velocity(in: self)
        if abs(velocity.x) >= abs(velocity.y) {
            // if velocity exists both x and y, the lower value side should be locked
            return ScrollDirection(direction: .horizontal, lockedAt: velocity.x == 0 ? nil : self.collectionView.contentOffset.y)
        } else {
            return ScrollDirection(direction: .vertical, lockedAt: velocity.y == 0 ? nil : self.collectionView.contentOffset.x)
        }
    }

    

    open func scrollViewWillEndDragging(_ scrollView: UIScrollView, withVelocity velocity: CGPoint, targetContentOffset: UnsafeMutablePointer<CGPoint>) {
        // vertical scroll should not call paginationEffect
        guard let scrollDirection = self.scrollDirection, scrollDirection.direction == .horizontal else { return }
        paginationEffect(scrollView, withVelocity: velocity, targetContentOffset: targetContentOffset)
    }

    open func scrollViewDidEndDragging(_ scrollView: UIScrollView, willDecelerate decelerate: Bool) {
        // handle the situation scrollViewDidEndDecelerating not being called
        if !decelerate { self.endOfScroll() }
    }

    // This function will be called when veritical scrolling ends
    open func scrollViewDidEndDecelerating(_ scrollView: UIScrollView) {
        self.endOfScroll()
    }

    /// Some actions need to be done when scroll ends
    private func endOfScroll() {
        // vertical scroll should not load page, handled in loadPage method
        loadPage()
        self.scrollDirection = nil
    }

    open func scrollViewDidScroll(_ scrollView: UIScrollView) {
        guard let scrollDirection = scrollDirection else { return }
        if let lockedAt = scrollDirection.lockedAt {
            if scrollDirection.direction == .horizontal {
                scrollView.contentOffset.y = lockedAt
            } else {
                scrollView.contentOffset.x = lockedAt
            }
        }
        // all day bar update and check scrollable range when scrolling horizontally
        guard flowLayout.sectionWidth != nil, scrollDirection.direction == .horizontal else { return }
        checkScrollableRange(contentOffsetX: scrollView.contentOffset.x)
        updateAllDayBar(isScrolling: true)
    }

    private func paginationEffect(_ scrollView: UIScrollView, withVelocity velocity: CGPoint, targetContentOffset: UnsafeMutablePointer<CGPoint>) {
        let currentContentOffset = scrollView.contentOffset
        let pageWidth: CGFloat = scrollType == .sectionScroll ? flowLayout.sectionWidth : contentViewWidth
        // current section will always get current section, applied floor Int here
        let currentSection = Int(currentContentOffset.x / flowLayout.sectionWidth)
        let currentPage = scrollType == .sectionScroll ? currentSection : (currentSection >= numOfDays ? 1 : 0)  // The divider section for 0 and 1 page is at numOfDays
        let isVelocitySatisfied = abs(velocity.x) > 0.4
        var shouldScrollToPage: Int

        if isVelocitySatisfied {
            // If velocity is satisfied, then scroll to next page or current page(currentSection calculated by floor Int)
            shouldScrollToPage = currentPage + (velocity.x > 0 ? 1 : 0)
        } else {
            // If velocity unsatisfied, then using half distance(round) to check whether scroll to next or current
            let scrollDistanceX = currentContentOffset.x - CGFloat(currentPage) * pageWidth
            shouldScrollToPage = currentPage + Int(round(scrollDistanceX / pageWidth))
        }
        let shouldScrollToContentOffsetX = CGFloat(shouldScrollToPage) * pageWidth
        // if shouldScrollToContentOffsetX equals currentContentOffsetX which means scrollViewDidEndDecelerating won't be called
        // This case is now handled in scrollViewDidEndDragging
        targetContentOffset.pointee = CGPoint(x: shouldScrollToContentOffsetX, y: currentContentOffset.y)
    }

    /// Load the page after horizontal scroll action.
    ///
    /// Can be overridden to do some operations before reload.
    open func loadPage() {
        // It means collectionView is scrolling back to previous contentOffsetX or It is vertical scroll
        // Each scroll should always start from the middle, which is contentViewWidth
        if collectionView.contentOffset.x == contentViewWidth { return }
        scrollType == .pageScroll ? loadPagePageScroll() : loadPageSectionScroll()
    }

    // sectionScroll load page
    private func loadPageSectionScroll() {
        let currentDate = getDateForContentOffsetX(collectionView.contentOffset.x)
        let currentInitDate = currentDate.add(component: .day, value: -numOfDays)
        self.initDate = currentInitDate
        self.forceReload()
    }

    /// pageScroll loading next page or previous page (Only three pages (3*numOfDays) exist at the same time)
    private func loadPagePageScroll() {
        let minOffsetX: CGFloat = 0, maxOffsetX = collectionView.contentSize.width - collectionView.frame.width
        let currentOffsetX = collectionView.contentOffset.x

        if currentOffsetX >= maxOffsetX {
            //load next page
            loadNextOrPrevPage(isNext: true)
        }
        if currentOffsetX <= minOffsetX {
            //load previous page
            loadNextOrPrevPage(isNext: false)
        }
    }

    private func loadNextOrPrevPage(isNext: Bool) {
        let addValue = isNext ? numOfDays : -numOfDays
        self.initDate = self.initDate.add(component: .day, value: addValue!)
        self.forceReload()
    }

}
```