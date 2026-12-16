1. 最小复现用例（@opentiny/vue-query-builder@3.32.0）
问题 1 已复现（可继续操作复现问题 2）
重置并重演
模拟业务 useRuleBuilder：规则生成器先挂载，config.fields[i].values 为 ref([])，接口 800ms 后返回并替换 .value。
问题 1（字段选项晚到不更新）：初始 value = '3'，800ms 选项到达后期望显示「已签到」，实际仍显示 3（打开值下拉也显示「暂无相关数据」），并伴随未捕获 Promise 异常。
问题 2（字段下拉高亮错位）：点击第一行「活动参与阶段」字段下拉 → 选择「表单名称」→ 再次打开该字段下拉，高亮项（.is-current）会落到最后一项「注册方式」，而非当前值「表单名称」。


3. 问题代码位置与根因（TinyVue 源码）
Vue 2 / Vue 3 共用同一份源码，行为差异来自 Vue 3 响应式调度（computed 脏检查时机）及源码中的 isVue2 / deep: true 监听差异。

问题 1：字段选项晚到不更新（computed 内调用模拟 Hook 导致空指针中断重渲染）
800ms 替换 activityValues.value 后，Rule.vue 的 r 计算属性确实被标记为脏并触发重算；但 Vue 3.4+/3.5 会在微任务队列的 refreshComputed 阶段（进入组件 render 之前）预求值 r，此时 hooks.getCurrentInstance() 返回 null。 useRule 先执行 useDeprecatedProps → useEffect → updateWorkInProgressHook，直接读取 instance.uid 抛出 TypeError: Cannot read properties of null (reading 'uid')，导致 Rule 更新被异常中断，RuleComponents.values 停留在空数组。 （同类在 computed 中调用模拟 Hook 的位置还包括 useRuleGroup.ts:54、useValueEditor.ts:44、useQueryBuilder.ts:394/416。）

// packages/vue/src/query-builder/src/components/Rule.vue (L57-60)
computed: {
  r(): any {
    return { ...this.$props, ...useRule(this.$props) }
  }
}

// packages/vue/src/query-builder/src/hooks/useRule.ts (L60, L156-159)
useDeprecatedProps('rule', !!ruleProp) // 内部调用 useEffect → updateWorkInProgressHook()
...
const values =
  valueSource === 'field'
    ? filterFieldsByComparator(fieldData, fields, operator)
    : (fieldData.values ?? getValues(field, operator))

// packages/vue/src/query-builder/src/utils/hooks/vue-hooks.ts (L54-61)
function updateWorkInProgressHook() {
  let instance = hooks.getCurrentInstance() as any
  if (isVue2) {
    instance = instance.proxy
  }
  // Vue 3 微任务预求值 computed 时 instance 为 null，此处抛 TypeError 中断更新
  if (!currentlyRenderingFiber || currentlyRenderingFiber.uid !== instance.uid) {
    renderHooks(instance)
  }
  ...
}
问题 2：字段下拉高亮落到最后一项（Tree 数据重建 + deep watch 强制触发 setCurrentNode）
切换字段为「表单名称」后，useQueryBuilder 重新生成 schema.fields 新数组引用 → FieldSelector.vue 的 treeOp.data 变化 → Tree 触发 watchData → store.setData(data) 重建所有 Node 实例。 由于 nodeKey="name" 未变，Vue 复用现有 TreeNode 组件并替换其 props.node；而 tree-node 上对 props.node.checked 设置了 { deep: true }（Vue 3 下会强制触发回调，即使 checked 仍为 false），导致每个节点依次执行 watchChecked → handleSelectChange → store.setCurrentNode(props.node)，最终高亮被最后一项「注册方式」覆盖。

// packages/vue/src/query-builder/src/components/FieldSelector.vue (L2-16, L59-66)
<tiny-select value-field="name" text-field="label" render-type="tree" :tree-op="treeOp" v-bind="bindProps" />
...
computed: {
  treeOp() {
    const data = this.formatField(this.options)
    return { nodeKey: 'name', data }
  }
}

// packages/renderless/src/tree/vue.ts (L242) & index.ts (L62-66)
watch(() => props.data, api.watchData, { deep: !isVue2 })
// watchData → state.store.setData(data) → newVal !== this.root.data 时重建所有 Node

// packages/renderless/src/tree-node/vue.ts (L132)
watch(() => props.node.checked, api.watchChecked, { deep: true })

// packages/renderless/src/tree-node/index.ts (L20-23, L69-73)
export const watchChecked = ({ api, props }) => (value) =>
  api.handleSelectChange(value, props.node.indeterminate)

export const handleSelectChange = ({ props, state }) => (checked, indeterminate) => {
  state.tree.state.store.setCurrentNode(props.node) // 每个节点重算时无条件抢占 currentNode
  ...
}
4. 修复方案建议（基础组件侧 · 最小风险根治方案）
不建议要求业务改写法，也不建议在低代码/页面模板层做兜底。综合架构演进与存量回归风险，建议采用精准切中根因、改动面极小且对存量零破坏的方案：

修复问题 1（query-builder 异步选项不更新 / 抛空指针）： 不建议在本次缺陷单中推倒重写整套 useQueryBuilder（684 行 + Vue 2/3 双端回归面过大），推荐精准去除 computed 内无效副作用并补齐空值保护：
① 短路/移除死代码副作用：useDeprecatedProps.ts 中 __RQB_DEV__ = false 恒为关闭态，短路其 useEffect 调用即可让 useRule / useRuleGroup 恢复为纯计算函数；
② 迁移轻量副作用：将 useValueEditor.ts:44 的 1 处 useEffect（数字型去逗号裁值）迁至 ValueEditor.vue 的 watch；
③ 底层空值兜底：在 vue-hooks.ts 的 updateWorkInProgressHook() 中对 instance 判空保护，防止 Vue 3 微任务预求值 computed 时再抛 NPE。（整套 React Fiber 模拟层迁回原生 setup() 可单列技术债排期。）
修复问题 2（tree-node 高亮落到最后一项）： tree-node 对布尔值监听误加 { deep: true } 本身属于 Vue 3 下的公共隐患（影响所有 tiny-tree 与 tiny-select[render-type="tree"] 动态刷新数据的场景），推荐直接修 tree-node/vue.ts，但不要动存量业务可能依赖的逻辑：
① 核心修复（仅 3 行，几乎零回归风险）：删除 packages/renderless/src/tree-node/vue.ts（L130-134）中 props.node.indeterminate / checked / expanded 三个布尔值监听多余的 { deep: true }——真正的勾选/展开变化（false ↔ true）依然 100% 正常触发，仅消除 Vue 3 下 props.node 重建时 false → false 的错误空触发，行为与 Vue 2 对齐；
② 暂不动高风险存量行为：保留 tree-node/index.ts:72 的 setCurrentNode 与 tree/vue.ts:242 的 watchData，避免破坏依赖“勾选同步高亮”或“原地变更 treeData 自动刷新”的存量业务；
③ 可选加分项：在 FieldSelector.vue 中仅提取 { name, label, disabled, children } 传给 treeOp.data，避免 values 晚到时触发不必要的整树重建。
// 推荐核心改动示意：

// 1) packages/vue/src/query-builder/src/utils/hooks/useDeprecatedProps.ts
export const useDeprecatedProps = (type: 'rule' | 'ruleGroup', newPropPresent: boolean) => {
  if (!__RQB_DEV__) return // 避免在 computed 中触发无意义的 useEffect → getCurrentInstance()
  ...
}

// 2) packages/vue/src/query-builder/src/utils/hooks/vue-hooks.ts (L54-62)
function updateWorkInProgressHook() {
  let instance = hooks.getCurrentInstance() as any
  if (!instance) return null // Vue 3 微任务预求值 computed 时的空值保护（调用方判空跳过）
  if (isVue2) instance = instance.proxy
  ...
}

// 3) packages/renderless/src/tree-node/vue.ts (L130-134) —— 去掉布尔值上多余的 { deep: true }
watch(() => props.node.indeterminate, api.watchIndeterminate)
watch(() => props.node.checked, api.watchChecked)
watch(() => props.node.expanded, api.watchExpanded)