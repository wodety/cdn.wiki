# Hook简介
Hook 是 React 16.8 的新增特性。它可以让你在不编写 class 的情况下使用 state 以及其他的 React 特性
# 动机
1. 在组件之间复用状态逻辑很难
**Hook 使你在无需修改组件结构的情况下复用状态逻辑**
2. 复杂组件变得难以理解
**Hook 将组件中相互关联的部分拆分成更小的函数（比如设置订阅或请求数据）**
3. 难以理解的 class。例如， class 是学习 React 的一大屏障。你必须去理解 JavaScript 中 this 的工作方式，class 不能很好的压缩，并且会使热重载出现不稳定的情况。
**Hook 使你在非 class 的情况下可以使用更多的 React 特性。**


# 实践总结
1. useEffect 对于函数依赖，尝试将该函数放置在 effect 内，或者使用 useCallback 包裹；
2. useEffect/useCallback/useMemo，对于 state 或者其他属性的依赖，根据 eslint 的提示填入 deps；
3. 如果不直接使用 state，只是想修改 state，用 setState 的函数入参方式（setState(c => c + 1)）代替；
4. 如果修改 state 的过程依赖了其他属性，尝试将 state 和属性聚合，改写成 useReducer 的形式。
5. 当这些方法都不奏效，使用 ref，但是依然要谨慎操作。