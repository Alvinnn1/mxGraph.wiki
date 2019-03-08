# mxGraph functions&&events:
* graph.setCellsLocked(bool) 设置元素是否锁定，包括大小位置连线等
* graph.setCellsResizable(bool) 设置元素能否改变大小
* graph.setAllowDanglingEdges(bool)  设置连接线能否断开与元素的链接
* graph.setDisconnectOnMove(bool)
* graph.setCellsDeletable(bool) 设置元素能否删除。选中按delete键
* graph.setCellsSelectable(bool) 设置元素能否被选中
* graph.setCellsMovable(bool) 元素能否移动
* graph.click 点击事件
* graph.dblClick 双击事件
# Usage
`//右击事件 
graph.click = function (me) {
        if (mxEvent.isRightMouseButton(me.getEvent())) {
          console.log('right click')
        }
      }`
