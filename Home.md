Welcome to the iview wiki!


iview有些地方设计的不太合理，自己按照需要改造一下
todo:
1. Carousel 不方便替换左右按钮和下方的切换按钮的样式
2. Form validate 把errors给吞掉了callback里只能访问到valid（Boolean），无法根据errors详情进行自定义操作
3. Select、Cascade等，其data比较臃肿，每个节点都非要提供label和value，实际没必要。
4. icon的种类不提符合“国情”，扩充下其type列表 -- 目前已有其它方案，虽不太优雅也能满足需要。
5. 给iview组件设置的class，其优先级低于iview自己的，跟iview的class写入机制有关，这并不合理。