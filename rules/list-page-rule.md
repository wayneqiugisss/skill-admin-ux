# 列表页 index.vue 规范 — list-page-rule.md

## 1. 模板整体结构

### 1.1 四层结构（强制）

任何标准 CRUD 列表页自上而下**固定四层**，顺序不可调换、不可插入第五层：

| 层级 | 名称 | 载体 | 是否必需 |
|---|---|---|---|
| 第一层 | **头部 Tab** | `div.page-tabs > el-tabs`（**下划线式，全站唯一形态**） | 可选 — 仅当同一页需要在多个视图间切换时使用 |
| 第二层 | **检索条件** | `div.search-wrap.search-wrap--dynamic`（配置驱动，带模式标识） | 必需（无任何检索条件时可整层省略） |
| 第三层 | **按钮** | `el-header` > `.left-panel` | 可选 — 有新增/批量操作等按钮时使用 |
| 第四层 | **表格** | `el-main.nopadding` > `scTable` | 必需 |

> **判定要点**：
> - 「搜索 / 重置 / 展开收起」属于**第二层**（贴在检索条件尾部），**不是**第三层。第三层只放业务动作按钮（新增、批量删除、导入导出等）。
> - 第一层 Tab 用于切换**同一实体的不同视图**（如「待审核 / 已通过 / 已驳回」、「全部 / 我创建的」）。若切换的是不同实体，应拆成两个菜单页，不要用 Tab 硬塞。
> - Tab 切换只改变检索参数并 `reload()` 表格，**不得**为每个 Tab 复制一份表格或一份检索区。
> - 检索条件统一走**配置驱动动态形态**（§2）：`searchFields.js` 声明字段 + 单个 `el-row` v-for 渲染，任意条件数同一形态，不再有「≤2 个条件二三层合并」的例外。

### 1.2 模板骨架

```
el-container
  └─ el-container direction="vertical"  ← 【强制】必须显式设置 direction="vertical"
       ├─ 第一层：头部 Tab（div.page-tabs）        ← 可选
       │    └─ el-tabs v-model="activeTab" @tab-change="onTabChange"
       ├─ 第二层：检索条件（div.search-wrap.search-wrap--dynamic，左缘灰色竖条模式标识）
       │    ├─ el-row.search-fields：v-for 全部可见条件（每行 3 格自动换行，row-gap 保留行间距）
       │    └─ 末行 el-row：搜索 + 重置 +（展开/收起，仅可见条件数超过 6 时渲染）
       ├─ 第三层：按钮（el-header）                ← 可选，无按钮时整层省略
       │    └─ .left-panel（新增按钮、批量操作等）
       └─ 第四层：表格（el-main.nopadding）
            └─ scTable（远程分页表格）
               ├─ 数据列
               └─ 操作列（固定右侧）
       └─ save 组件（条件渲染 v-if="dialog.save"）
```

> **强制要求**：内层 `<el-container>` 必须添加 `direction="vertical"` 属性，固定垂直布局。原因是 Element Plus 的 `<el-container>` 默认根据直接子元素自动检测方向：如果子元素包含 `<el-header>` 或 `<el-footer>` 则自动为 `column`，否则为 `row`。当第三层 `el-header` 被省略时，会导致检索区与表格区意外左右排列。`direction="vertical"` 可消除这种隐式依赖。

> **左右布局（分类面板 + 列表）**：若业务存在稳定的分类维度（标签组→标签、单位类型→单位、部门→人员），整个页面改为「左分类 + 右列表」，左侧面板一律按 **§11** 实现，右侧仍是本节四层结构、时序完全沿用以下规范。


### 1.3 第一层：头部 Tab（可选）

仅当同一页需要切换**同一实体的不同视图**时才加这一层；无切换需求时整层省略，检索条件直接成为页面第一层。

```html
<!-- # 第一层：头部 Tab -->
<div class="page-tabs">
	<el-tabs v-model="activeTab" @tab-change="onTabChange">
		<el-tab-pane label="待审核" name="0"></el-tab-pane>
		<el-tab-pane label="已通过" name="1"></el-tab-pane>
		<el-tab-pane label="已驳回" name="2"></el-tab-pane>
		<el-tab-pane label="全部" name=""></el-tab-pane>
	</el-tabs>
</div>
```

```js
data() {
	return {
		activeTab: '0',
		// ...
	};
},
methods: {
	// Tab 切换只改检索参数并重载表格，不复制检索区/表格
	onTabChange() {
		this.search.auditStatus = this.activeTab;
		this.$refs.table.reload({ auditStatus: this.activeTab });
	}
}
```

> **强制约定**：
> - `el-tab-pane` 只写 `label` + `name`，**内容为空** —— Tab 只做筛选切换，不要把表格塞进 `el-tab-pane` 里。表格始终是第四层那一份，由 `activeTab` 驱动参数。
> - Tab 值必须与后端筛选字段取值一致（如 `auditStatus` 的 `'0'/'1'/'2'`），「全部」用空字符串 `''`。
> - 切换用 `reload()`（替换参数并回到第一页、清空选中/排序/筛选），**不要用 `upData()`**（`upData` 是合并参数，会残留上一个 Tab 的条件）。
> - Tab 与第二层检索条件同时存在时，Tab 的字段不要再在检索条件里重复出现一遍。
> - `el-tabs` 默认 `tab-position="top"`，不需要显式写。
> - **只能下划线式（全站唯一形态）**：容器固定 `div.page-tabs > el-tabs`（默认 `type`，**不写 `type="card"`、不套 `el-header.header-tabs`、不自造第二种形态**）；需展示状态数量时用 `el-badge` 内联在 Tab 内即可，形态不变；样式逐字取 `style-css-rule.md` §1/§2.1。

---

## 2. 第二层：检索条件规范（配置驱动动态检索区）

> 本节为头部检索条件的**唯一处理方案**，取代旧版「手写多个 el-row 按行切条件」与「≤2 个条件二三层合并」两套形态。真实参照：`eXproduct/products/manage/index.vue` + 同目录 `searchFields.js`；可复制代码：`demos/search-fields-demo.js` + `demos/index.vue`。

### 2.1 单一事实来源：searchFields.js（强制）

**全部检索条件声明在 index.vue 同目录的 `searchFields.js`**，导出 `SEARCH_FIELDS`（字段描述数组）与 `createSearch()`（初始值工厂）。页面模板、展开收起、重置初始值、搜索入参构造全部由这份配置派生——**增删一个字段只改这一个文件**，布局自动整体重排，行内永不留缺格。

字段描述契约：

| 键 | 必需 | 说明 |
|---|---|---|
| `key` | ✅ | `search` 模型键（v-model 落点），camelCase |
| `label` | ✅ | prefix 文案（§3） |
| `type` | ✅ | 控件类型：`input` / `select` / `dict` / `cascader` / `daterange` / `number`；已登记扩展类型见下方白名单注 |
| `placeholder` | 建议 | 占位文案（**input / number 默认「请输入」+ 字段名**，见 §3.5；`daterange` 用组件内置起止占位；`number` 不支持 prefix，靠它承载字段名） |
| `hiddenKey` | 可选 | 内置字段隐藏清单键（与表格列 `showField` 同口径）；不配置则常显 |
| `optionsKey` | select/cascader | 下拉数据源在页面 `options` 里的键 |
| `optionLabel` / `optionValue` | select | 选项对象的显示名 / 值键（如 `name` / `id`） |
| `dictCode` | dict | 字典编码，取模块 `dict.js` 常量（禁字面量，见 `dict-rule.md`） |
| `props` | cascader | `el-cascader` 的 props（级联单选 / 父子联动多选等） |
| `multiple` | 可选 | 级联多选标记，驱动 `collapse-tags` / `collapse-tags-tooltip` |
| `initial` | ✅ | 重置初始值（`createSearch` 据此生成，数组自动克隆） |
| `paramKey` | 可选 | 搜索入参键，缺省同 `key`（如 `scopeIdList` → `scopeIds`） |
| `normalize` | ✅ | 草稿值 → 搜索入参的折算函数（空值收敛、区间拼串、单值转 List 等） |

```js
// searchFields.js —— 检索条件配置（单一事实来源）
export const SEARCH_FIELDS = [
	{ key: 'taxName', label: '税率名称', type: 'input', placeholder: '请输入税率名称', initial: '', normalize: value => value || null },
	{ key: 'taxStatus', label: '状态', type: 'dict', dictCode: DISABLED_STATUS_DICT_CODE, placeholder: '状态', initial: null,
		paramKey: 'taxStatusList', normalize: value => (value === null || value === '' ? null : [value]) },
	{ key: 'createTimeRange', label: '创建时间', type: 'daterange', initial: null,
		normalize: value => (value && value.length === 2 ? value.join(',') : null) }
	// …新增 / 删除字段只改这份清单
];

// 搜索条件初始值：data 与重置共用同一份，随配置增删自动跟随，避免两处漂移
export const createSearch = () => {
	const search = {};
	SEARCH_FIELDS.forEach(field => {
		search[field.key] = Array.isArray(field.initial) ? [...field.initial] : field.initial;
	});
	return search;
};
```

> **控件类型白名单**：`input`（el-input）/ `select`（el-select + el-option）/ `dict`（dict-select）/ `cascader`（el-cascader）/ `daterange`（sc-date-picker）/ `number`（el-input-number，不支持 prefix，用 placeholder）。新增控件类型必须先在模板补齐 `v-else-if` 渲染分支并登记到本表，禁止页面绕过配置私写控件。
> **已登记扩展类型**（首个落地页 `eXproduct/products/manage`，模板分支与配置注释均已就位）：`brand`（BrandSelect 远程搜索品牌单选，适用万级主数据，prefix 由组件内置「品牌」承载）/ `attr`（AttrFilterControl 模板动态字段控件，描述符由 `attrSearchFieldOf` 映射，值落页面 `attrSearch` 草稿、搜索时收集为 `attrFilters` JSON，不走 `search` 模型与 normalize）。
> **normalize 口径**：文本 `value || null`（空串不下发）；字典 / 级联单选 `value || null`；多选数组 `value && value.length ? value : null`；日期区间 `value && value.length === 2 ? value.join(',') : null`；后端要 List 的在 normalize 里包数组并配 `paramKey`。

### 2.2 渲染：单个 el-row + v-for（强制）

**全部条件渲染在同一个 `el-row.search-fields` 里**，`v-for="(field, index) in visibleSearchFields"`，每格 `<el-col :span="8">` 按配置顺序自动换行（每行 3 格）：

- `span` 固定 8（24 ÷ 3），**禁止** 6 / 12 / 16 / 24，禁止空 `el-col` 占位；一行 3 格、两行共 **6 个可视条件**，第 7 个起收起（§2.3）
- **禁止手写多个 el-row 按行切条件**——增删 / 隐藏字段后 v-for 整体重排，空缺天然落在行尾，不存在「删一个字段中间缺一格」
- **行间距必须保留**：`.search-fields { row-gap: 10px; margin-bottom: 10px; }`——换行产生的行与行之间保持 10px，不能贴死；条件区与按钮行之间同样 10px（样式见 `style-css-rule.md` §1）
- 容器统一 `class="search-wrap search-wrap--dynamic"`，禁止行内容器 style；控件按 `field.type` 分发（完整模板见 `demos/index.vue`）
- **模式标识必须挂**：`search-wrap--dynamic` 修饰类渲染左缘 3px 灰色（`#909399`）圆角竖条（落在左 padding 留白内，不占控件位），**灰色即「该页已按 6 个可视统一优化」的标识**（主色 `var(--el-color-primary)` 为未统一的历史形态）；旧版手写固定行检索区不带此修饰类，禁止给旧形态页面补挂（样式见 `style-css-rule.md` §1）：

```html
<!-- # 第二层：检索条件（配置驱动：全部条件同一个 el-row，每行 3 格自动换行） -->
<div class="search-wrap search-wrap--dynamic">
	<el-row :gutter="20" class="search-fields">
		<el-col
			v-for="(field, index) in visibleSearchFields"
			:key="field.key"
			:span="8"
			:class="{ 'default-hide': !searchExpanded && index >= 6 }"
		>
			<el-input v-if="field.type === 'input'" v-model="search[field.key]" :placeholder="field.placeholder" clearable @keyup.enter="upsearch">
				<template #prefix><span class="prefix-label">{{ field.label }}</span></template>
			</el-input>
			<dict-select
				v-else-if="field.type === 'dict'"
				v-model="search[field.key]"
				:dict-code="field.dictCode"
				:placeholder="field.placeholder"
				clearable
				style="width: 100%;"
				need-prefix
				:prefix="field.label"
			></dict-select>
			<!-- select / cascader / daterange / number 分支同构，见 demos/index.vue -->
		</el-col>
	</el-row>

	<!-- # 末行：搜索 + 重置 +（展开/收起，仅可见条件 > 6 时渲染） -->
	<el-row :gutter="20">
		<el-col :span="24">
			<div style="display: flex;">
				<el-button type="primary" icon="el-icon-search" @click="upsearch">搜索</el-button>
				<el-button icon="el-icon-refresh" @click="resetSearch">重置</el-button>
				<el-button
					v-if="searchCollapsible"
					type="text"
					:icon="searchExpanded ? 'el-icon-arrow-up' : 'el-icon-arrow-down'"
					style="margin-right: 10px;"
					@click="searchExpanded = !searchExpanded"
				>{{ searchExpanded ? '收起' : '展开' }}</el-button>
			</div>
		</el-col>
	</el-row>
</div>
```

### 2.3 展开 / 收起（全站统一以 6 个可视为阈值）

判定基于**可见条件**（配置清单经隐藏清单过滤后），不是配置总数。全站统一按 **两行 6 个可视** 处理，不再按页面选档：

| 判定点 | 写法 | 含义 |
|---|---|---|
| 模板收起 | `index >= 6` | 可见清单第 7 个起挂 `.default-hide` |
| `searchCollapsible` | `visibleSearchFields.length > 6` | 可见数 ≤ 6 时「展开/收起」入口自动不渲染 |
| 展开效果 | 全量展示 | 收起时显示前 6 个（两行 × 3 格） |

- **6 个可视（两行 × 3 格）是统一硬要求**：可见条件 ≤ 6 的页面首屏完整展示、不出现按钮；第 7 个起才折叠，首屏不被筛选区挤占
- **阈值写死，禁止运行时切换**：模板 `index >= 6` 与 computed `length > 6` 必须成对出现，禁止按条件数动态算可视数，禁止再按页面分成 3 / 6 两档
- 隐藏清单命中的字段不计数，接口回填后可见数变化由 `searchCollapsible` 自动适配，无需手改
- 存量页面已按本规则全量统一：检索区左缘竖条改灰（`#909399`）即为「已统一」标识，主色竖条即未统一

```js
computed: {
	// 可见检索条件：按 hiddenKey 过滤（与表格列 showField 同口径）；无隐藏机制的页面直接返回 SEARCH_FIELDS
	visibleSearchFields() {
		return SEARCH_FIELDS.filter(field => !field.hiddenKey || this.showField(field.hiddenKey));
	},
	// 6 个可视：可见条件 > 6 才折叠（模板 index >= 6 与之成对）
	searchCollapsible() {
		return this.visibleSearchFields.length > 6;
	}
}
```

> 与旧规范的关键差异：`searchExpanded` / `searchCollapsible` / `.default-hide` 是**常驻骨架**，条件数变化（含运行时隐藏清单回填）自动适配，**不再需要**「≤6 个时手工删按钮 / 删 computed / 删样式」——配置驱动下条件数本来就是动态的。
> 收起态判定的 `index` 是可见清单内的序号，不是配置序号；写 `index >= 6`，与 `searchCollapsible` 的阈值成对出现。

### 2.4 搜索 / 重置与入参构造（配置派生）

- 搜索按钮 `type="primary"` + `icon="el-icon-search"`；**重置按钮必须紧跟其后**，`icon="el-icon-refresh"`；展开/收起排最后，是第二层唯一允许 `type="text"` 的按钮
- 入参构造**遍历可见字段按 `normalize` 折算**，禁止 `{...this.search}` 直传——被隐藏的字段不下发，新增字段只需在配置里声明 normalize：

```js
// 读取草稿条件（仅点「搜索」时调用）：隐藏字段不入参
buildFilters() {
	const filters = {};
	this.visibleSearchFields.forEach(field => {
		filters[field.paramKey || field.key] = field.normalize(this.search[field.key]);
	});
	return filters;
},
upsearch() {
	this.$refs.table.upData(this.buildFilters());
},
// 重置：初始值由配置派生，禁止手写第二份字面量
resetSearch() {
	this.search = createSearch();
	this.searchExpanded = false;
	this.$refs.table.upData({});
}
```

- 与字段绑定的搜索前提示（如「父级品类精确匹配」警告）须先判该字段是否可见，隐藏时跳过
- 本地数据表格（无 apiObj）同口径：`buildFilters` 结果存入已生效筛选态，供列表与 Tab 计数共用

### 2.5 动态字段来源与增删流程

1. **增删字段**：只改 `searchFields.js`（布局 / 折叠 / 重置 / 入参全自动跟随）；下拉数据源在页面 `options` 补对应 `optionsKey`。
2. **隐藏裁剪**：`hiddenKey` 与表格列 `showField` 同口径（租户模板 prop ∪ 模板 DB 配置）；隐藏后布局自动重排、入参自动剔除。隐藏清单来自接口时，`visibleSearchFields` 必须依赖响应式来源（data / computed），保证回填后视图跟随。
3. **后端下发动态字段**：把接口返回映射成同构字段描述（key / label / type / options / initial / normalize）后并入清单，渲染层零改动。
4. **存量页面**：admin/src/views 全量 index.vue 检索区已完成配置驱动改造（117 页，含双容器/页签裁剪等特殊形态），一律按本节口径维护，**禁止回退为手写固定行**；旧形态（手写多 el-row、≤2 条件合并行）仅作为历史参照。
5. **特殊形态映射**（存量改造已验证的口径）：
   - **双检索容器**（双 Tab 各自一份检索，如 credit/deposit manage）：`searchFields.js` 导出两份清单（`ACCT_SEARCH_FIELDS` / `ADJUST_SEARCH_FIELDS`）+ 各自 `create*Search()`，另导出 `SEARCH_FIELDS` 别名指向主清单；每容器一份 `visible*SearchFields` / `*SearchCollapsible` 与展开切换，共用一个 `searchExpanded`。
   - **控件随页签裁剪**（如 rebate/pool）：字段加 `tab: 'account'` 标记，`visibleSearchFields` 追加 `(!field.tab || field.tab === this.activeTab)` 过滤；入参需全量下发时遍历 `SEARCH_FIELDS` 而非可见清单（upData 合并语义，空值也要显式带上）。
   - **日期拆分双键 / 复杂入参**：字段标 `skipParam: true`，循环跳过，拆分代码原样保留在入参方法内（别名展开为 `this.search.*`）。
   - **状态 Tab spread**（`...this.tabParams`）：spread 与分页键作为初始化 extras 保留，检索字段逐键折算进 `normalize`（含 forEach 批量 Number / 单键 if 守卫）。
   - **常驻骨架**：`searchExpanded` 必须保留在 data（模板双向绑定需响应式声明，computed 只接管可见清单/折叠判定）；≤3 条件时展开入口由 `v-if="searchCollapsible"` 自动不渲染，不手工删结构。
   - **≤2 条件配置驱动合并行**（如 setting/role、setting/dept、customers/area、merchants/area 及其镜像 eXmerchant/base/area）：检索与第三层合并为单个 `el-header`，左 `.left-panel` 置功能按钮（普通页）或上下文提示（左右布局页的区域路径 + 计数），右 `.right-panel > .right-panel-search` 置筛选；控件仍由 `v-for visibleSearchFields` 按 `field.key` 分发（配置驱动不变，模型/重置/入参随清单跟随），搜索 + 重置按钮带文案置最右；不挂 `search-wrap--dynamic`、不写检索区页面样式（全局 fix.scss / app.scss 已覆盖），豁免 prefix 与展开收起；`searchExpanded` 仍常驻 data，`searchCollapsible` 可省。仅适用于条件稳定 ≤2 的页面，条件跨过 2↔3 时整体换回动态骨架。
   - **头部筛选条件在各状态下一致**：同一页面的状态 Tab 只切换检索参数并 reload，不按 Tab 裁剪 / 替换 / 隐藏检索字段，各状态下条件集与布局保持一致（上文「控件随页签裁剪」仅作存量历史形态保留，新增与改造页面一律按一致口径落地）。
   - **normalize 纯函数红线**：`searchFields.js` 的 normalize 必须是入参 value 的纯函数——禁止引用模块外自由变量（如守卫里的 `status`）、禁止 `this.*`（模块级箭头函数 this 不指向组件）、禁止折叠成常量（`() => null` / `() => true` 会丢失条件或恒下发）；守卫逻辑（Number 归一 + 枚举判定、trim、勾选才带参）必须完整折进 `value => ...` 体内，页面入参方法里被接管的补偿块同步删除。审计探针：`normalize:\s*(\(\)\s*=>|value\s*=>\s*\(this\.)` 全仓零命中。


---

## 3. 筛选组件 prefix 前缀规范（强制）

**所有筛选组件必须使用 prefix（原生插槽或组件 props）。**

> prefix 文案由字段配置的 `label` 统一下发（`<span class="prefix-label">{{ field.label }}</span>` / `:prefix="field.label"`），不在模板里逐处硬编码；`number` 类控件不支持 prefix，用 `placeholder` 承载字段名。
> **placeholder 口径见 §3.5**：input 类检索条件占位文案默认「请输入」+ 字段名。

| 组件 | prefix 方式 | 推荐写法 |
|---|---|---|
| `el-input` | `#prefix` 插槽 | 见 3.1 |
| `DictSelect` | `need-prefix` + `prefix` prop | 见 3.2 |
| `el-input-number` | 不支持 prefix 插槽，改用 `placeholder` | 见 3.3 |
| `sc-date-picker` | `need-prefix` + `prefix` prop | 见 3.4 |

### 3.1 el-input（#prefix 插槽）

```html
<el-input
  v-model="search.taxName"
  placeholder="请输入税率名称"
  clearable
  @keyup.enter="upsearch"
>
  <template #prefix>
    <span class="prefix-label">税率名称</span>
  </template>
</el-input>
```

> `#prefix` 插槽是 Element Plus 原生支持的。文字统一用 `<span class="prefix-label">`，颜色 `#909399` 由 `.prefix-label` 提供（样式见 `style-css-rule.md` §1）——**禁止**在每处 prefix 上重复写行内 `style="color: #909399;"`。
> 文本类条件建议加 `@keyup.enter="upsearch"`，回车即搜。
> **字段名必须使用 camelCase**（如 `taxName` 而非 `tax_name`），详见 `field-naming-rule.md`。

### 3.2 DictSelect（need-prefix + prefix prop）

```html
<dict-select
  v-model="search.taxStatus"
  dict-code="disabled_status"
  placeholder="状态"
  clearable
  style="width: 100%;"
  need-prefix
  prefix="状态"
></dict-select>
```

### 3.3 el-input-number（controls-position + placeholder）

```html
<el-input-number
  v-model="search.taxSort"
  :min="0"
  :step="1"
  placeholder="请输入排序"
  style="width: 100%;"
  clearable
  controls-position="right"
></el-input-number>
```

> **强制规则**：
> - 数字组件**必须**使用 `el-input-number`，禁止使用 `el-input type="number"`
> - **必须**添加 `controls-position="right"`（+/- 按钮在右侧）

### 3.4 sc-date-picker（need-prefix + prefix prop）

```html
<sc-date-picker
  v-model="search.createTimeRange"
  type="daterange"
  range-separator="至"
  start-placeholder="开始"
  end-placeholder="结束"
  value-format="YYYY-MM-DD"
  style="width: 100%;"
  clearable
  need-prefix
  prefix="创建时间"
/>
```

> 日期组件**必须**使用 kebab-case `<sc-date-picker>`，禁止使用 PascalCase `<ScDatePicker>`。

### 3.5 placeholder 占位文案口径（强制）

**检索条件中凡是输入类控件（`el-input` / `el-input-number`），placeholder 默认加「请输入」前缀 + 字段名**，与 prefix 的字段名形成「标签 + 动作提示」的完整语义：

| 控件类型 | placeholder 口径 | 示例 |
|---|---|---|
| `input`（el-input） | **「请输入」+ 字段名**（默认强制） | `请输入商品标题` / `请输入税率名称` |
| `number`（el-input-number） | **「请输入」+ 字段名**（无 prefix，占位承载字段名） | `请输入排序` |
| `select` / `dict` / `cascader` | 选择类口径不变：「全部xx」或「请选择xx」 | `全部品牌` / `请选择状态` |
| `daterange` | 组件内置起止占位，不另配 | `开始日期` / `结束日期` |

```js
// searchFields.js —— input 类占位一律「请输入」前缀
{ key: 'title', label: '商品标题', type: 'input', placeholder: '请输入商品标题', initial: '', normalize: value => value }
```

> - 配置驱动页面只改 `searchFields.js` 的 `placeholder`，模板 `:placeholder="field.placeholder"` 自动跟随；旧形态手写检索区的 input 同口径补齐；utils 里的检索字段工厂（如 `priceSearchFields`）与左侧面板过滤输入框同口径。
> - **i18n 页面**：复用字段 label 的绑定改包一层公共键 `:placeholder="$t('common.inputOf', { name: field('xxx') })"`（`common.inputOf = '请输入{name}'`，与 `common.allOf` 同层）；专属占位键（`xxxPlaceholder` / `searchPlaceholder`）直接在语言包值里加前缀；禁止改 `field.*` 字段名本身（表格列头共用）。
> - 已有「请输入」前缀的不重复叠加（禁止「请输入请输入xx」）；带业务限定的占位（如「请输入手机号 / 邮箱」）保留限定部分，只确保前缀存在。
> - 本口径只约束**检索条件**；表单（save.vue / 抽屉）内的 placeholder 不受此条强制。

---

## 4. 第三层：按钮（操作栏，可选）

> 第三层 `el-header` 为**可选结构**：有新增、批量操作等按钮时添加，无按钮时直接省略。
> 本层只放**业务动作按钮**；「搜索 / 重置 / 展开收起」属于第二层，不要挪到这里。

### 4.1 有操作按钮时（新增、批量操作等）

第二层为独立 `.search-wrap`（配置驱动检索区，§2）。

```html
<el-header style="height: auto;">
  <div class="left-panel">
    <el-button type="primary" icon="el-icon-plus" @click="add">新增模块名</el-button>
    <!-- 可扩展：批量删除、导出、导入等操作按钮 -->
  </div>
</el-header>
```

### 4.2 无操作按钮时（省略 el-header）

不添加 `el-header`，第二层 `.search-wrap` 下方直接接第四层 `el-main.nopadding` 即可。此时内层 `<el-container>` 的 `direction="vertical"` 尤其不能省（§1.2）。

---

## 5. 第四层：表格（scTable）规范

### 5.1 scTable 配置

```html
<scTable
  ref="table"
  stripe
  border
  remoteSort
  :apiObj="apiObj"
  remoteFilter
  row-key="主键字段"
>
```

| 属性 | 说明 | 必填 |
|---|---|---|
| `ref="table"` | 表格引用 | 是 |
| `stripe` | 斑马纹 | 是 |
| `border` | 边框 | 是 |
| `remoteSort` | 远程排序 | 是 |
| `:apiObj` | 绑定 API 对象 | 是 |
| `remoteFilter` | 远程筛选 | 是 |
| `row-key` | 行数据主键 | 推荐 |

### 5.2 apiObj 绑定

```javascript
data() {
  return {
    apiObj: this.$API.模块名.list,
  };
}
```

`apiObj` 直接绑定模块的 `list` API 对象（包含 `url` 和 `get` 方法）。

### 5.3 普通数据列

```html
<el-table-column label="税率编码" prop="taxCode" width="180"></el-table-column>
<el-table-column label="税率名称" prop="taxName" min-width="180"></el-table-column>
```

> **prop 必须使用 camelCase**（与 Java 接口返回字段名一致），禁止使用 snake_case（如 `tax_code`）。

### 5.4 格式化列（金额、税率、日期段等）

```html
<el-table-column label="税率值" prop="taxValue" width="120">
  <template #default="scope">
    {{ (scope.row.taxValue * 100).toFixed(2) }}%
  </template>
</el-table-column>
```

> 格式化列中 `scope.row` 的字段名也必须是 camelCase。

### 5.5 状态列（el-switch 行内切换）

```html
<el-table-column label="状态" prop="taxStatus" width="100">
  <template #default="scope">
    <el-switch
      v-model="scope.row.taxStatus"
      @change="changeStatus($event, scope.row)"
      :loading="scope.row.$switch_status"
      :active-value="1"
      :inactive-value="0"
    ></el-switch>
  </template>
</el-table-column>
```

> 状态列使用 `el-switch` 组件，配合 `changeStatus` 方法实现行内切换，无需打开抽屉。

### 5.6 创建/更新信息列（规范格式）

```html
<el-table-column label="创建时间" prop="createTime" width="170"></el-table-column>
<el-table-column label="更新时间" prop="updateTime" width="170"></el-table-column>
```

> 系统通用字段使用 camelCase：`createTime`、`updateTime`、`createBy`、`updateBy`。

### 5.7 字典值列（状态 / 类型 / 来源）

字典值的文案与颜色**不写在页面里**，统一用全局组件 `<sc-dict-label>`（无需 import）：

```javascript
// columns.js —— 字典列只标 dictCode，编码引用模块 dict.js 的常量
import { SOURCE_AUTH_STATUS_DICT_CODE, SOURCE_TYPE_DICT_CODE } from '../../customers/source/dict';

export const tableColumns = [
	{ prop: 'custName', field: 'custName', minWidth: 240 },
	{ prop: 'sourceType', field: 'sourceType', width: 110, align: 'center', dictCode: SOURCE_TYPE_DICT_CODE },
	{ prop: 'certStatus', field: 'certStatus', width: 110, align: 'center', dictCode: SOURCE_AUTH_STATUS_DICT_CODE }
];
```

```html
<el-table-column v-for="col in tableColumns" :key="col.prop" :prop="col.prop" :label="field(col.field)" :width="col.width" :align="col.align">
	<template #default="scope">
		<scDictLabel v-if="col.dictCode" :dict-code="col.dictCode" :model-value="scope.row[col.prop]" />
		<template v-else>{{ scope.row[col.prop] }}</template>
	</template>
</el-table-column>
```

禁止写法与完整契约见 `dict-rule.md` §3：不写 `<el-tag>{{ $DICT.getDictName(...) }}</el-tag>`、不留 `xxxText`/`xxxTagType` 双方法、一列一个具名 slot。

---

## 6. 操作列规范

固定在表格右侧。**默认**包含「查看」「编辑」「删除」三个按钮，但**按业务裁剪**：

- 配置类页面（配置抽屉承载全部编辑）行操作统一用「**配置**」，不再写「编辑」
- 业务上不允许删除/查看的列表（如订单确认分组）可以只留「编辑/配置」一个按钮，此时列宽收到 `100px` 左右并去掉 `el-button-group` 包裹
- 「查看」模式（`readonly`）仍须由 save 组件支持（`open('view')`），只是不一定暴露行按钮

标准三按钮写法：

```html
<el-table-column :label="$t('common.operation')" fixed="right" width="200">
  <template #default="scope">
    <el-button-group>
      <el-button text type="primary" size="small" @click="table_view(scope.row)">
        {{ $t('common.view') }}
      </el-button>
      <el-button text type="primary" size="small" @click="table_edit(scope.row, scope.$index)">
        {{ $t('common.edit') }}
      </el-button>
      <el-button text type="primary" size="small" @click="table_del(scope.row, scope.$index)">
        {{ $t('common.delete') }}
      </el-button>
    </el-button-group>
  </template>
</el-table-column>
```

> **删除规则**：使用 `this.$confirm()` 二次确认，禁止使用 `el-popconfirm`，禁止直接删除。
> 确认逻辑写在 `table_del` 方法内部（见 7.3），模板中按钮直接绑定 `@click="table_del"`。

### 6.1 条件显示的删除按钮

当删除按钮需要根据行状态控制显隐时，将 `v-if` 直接写在 `el-button` 上：

```html
<el-button
  v-if="scope.row.status === 0"
  text type="primary" size="small"
  @click="table_del(scope.row, scope.$index)"
>{{ $t('common.delete') }}</el-button>
```

> **禁止**：不要用 `el-popconfirm` 包裹后再加 `v-if`，直接在 `el-button` 上控制显隐。

---

## 7. Script 骨架规范

### 7.1 导入与组件注册

```javascript
import save from "./save";
// 按需引入非全局注册组件
import DictSelect from "@/components/DictSelect/index.vue";
import ScDatePicker from "@/components/ScDatePicker/index.vue";

export default {
  name: "platform-base-setting-tax-rate",
  components: {
    save,
    DictSelect,    // 如果使用了 DictSelect
    ScDatePicker,  // 如果使用了 sc-date-picker
  },
```

### 7.2 data 数据结构

```javascript
data() {
  return {
    dialog: {
      save: false,
    },
    apiObj: this.$API.system.taxRate.list,
    // search 初始值由配置派生（searchFields.js 的 createSearch），禁止手写第二份字面量
    search: createSearch(),
    // 展开状态常驻声明：可见条件数动态变化，折叠骨架自动适配（§2.3）
    searchExpanded: false,
  };
}
```

```javascript
computed: {
  // 可见检索条件：按 hiddenKey 过滤（与表格列 showField 同口径）；无隐藏机制的页面直接返回 SEARCH_FIELDS
  visibleSearchFields() {
    return SEARCH_FIELDS.filter(field => !field.hiddenKey || this.showField(field.hiddenKey));
  },
  // 6 个可视：可见条件 > 6 才折叠（模板 index >= 6 与之成对）
  searchCollapsible() {
    return this.visibleSearchFields.length > 6;
  }
}
```

> **search 字段名必须使用 camelCase**，与 Java 接口查询参数保持一致。
> **展开/收起由可见条件数动态判定**：`searchExpanded` / `searchCollapsible` / `.default-hide` 常驻骨架，条件增删或隐藏清单回填后自动适配（详见 §2.3）。

### 7.3 方法定义

```javascript
methods: {
  // 新增
  add() {
    this.dialog.save = true;
    this.$nextTick(() => {
      this.$refs.saveDialog.open();
    });
  },

  // 查看
  async table_view(row) {
    this.dialog.save = true;
    await this.$nextTick();
    const dialog = await this.$refs.saveDialog.open("view");
    dialog.setData(row);
  },

  // 编辑
  async table_edit(row) {
    this.dialog.save = true;
    await this.$nextTick();
    const dialog = await this.$refs.saveDialog.open("mod");
    dialog.setData(row);
  },

  // 删除（局部删除，$confirm 二次确认）
  async table_del(row, index) {
    try {
      await this.$confirm('确定要删除该记录吗？', '提示', { type: 'warning' });
    } catch {
      return; // 用户取消
    }
    var res = await this.$API.system.taxRate.delete.delete(row.id);
    if (res.code == 200) {
      this.$refs.table.tableData.splice(index, 1);
      this.$message.success(this.$t('common.deleteSuccess'));
    } else {
      this.$alert(res.message, this.$t('common.operationFailed'), { type: "error" });
    }
  },

  // 状态切换
  async changeStatus(val, row) {
    var oldStatus = val === 1 ? 0 : 1;
    row.taxStatus = oldStatus;
    row.$switch_status = true;
    try {
      var submitData = { id: row.id, taxStatus: val };
      var res = await this.$API.system.taxRate.mod.put(submitData);
      if (res.code == 200) {
        delete row.$switch_status;
        row.taxStatus = val;
        this.$message.success(this.$t('common.operationSuccess'));
      } else {
        row.taxStatus = oldStatus;
        delete row.$switch_status;
        this.$alert(res.message, this.$t('common.tip'), { type: 'error' });
      }
    } catch (error) {
      row.taxStatus = oldStatus;
      delete row.$switch_status;
      this.$message.error(this.$t('common.operationFailed'));
    }
  },

  // 搜索：遍历可见字段按 normalize 折算入参（空值收敛 / 单值转 List / 区间拼串都在配置里），
  // 被隐藏的字段不下发；禁止 {...this.search} 直传
  upsearch() {
    const params = {};
    this.visibleSearchFields.forEach(field => {
      params[field.paramKey || field.key] = field.normalize(this.search[field.key]);
    });
    this.$refs.table.upData(params);
  },

  // 重置搜索条件：初始值由配置派生，再清空参数重载表格
  resetSearch() {
    this.search = createSearch();
    this.searchExpanded = false;
    this.$refs.table.upData({});
  },

  // 操作结果回调
  async handleSuccess(data, mode) {
    if (mode == "add") {
      this.$refs.table.refresh();
    } else if (mode == "mod") {
      // 重新查询后端最新数据，确保所有字段（含计算字段、状态文本等）与数据库一致
      var res = await this.$API.system.taxRate.get.get(data.id);
      if (res.code == 200) {
        this.$refs.table.tableData
          .filter(item => item.id == data.id)
          .forEach(item => Object.assign(item, res.data));
      }
    }
  },
},
```

---

## 8. 强制要求

| # | 要求 |
|---|---|
| ✅ | 页面自上而下固定四层：头部 Tab（可选）→ 检索条件 → 按钮（可选）→ 表格（§1.1） |
| ✅ | **检索条件配置驱动**：`searchFields.js` 的 `SEARCH_FIELDS` 是唯一事实来源，单个 `el-row.search-fields` + `v-for="visibleSearchFields"` 渲染，每格 `:span="8"` 自动换行（一行 3 格，可视上限 6 个，见 §2.3） |
| ✅ | **行间距必须保留**：`.search-fields { row-gap: 10px; margin-bottom: 10px; }`，换行后行与行之间不能贴死（§2.2） |
| ✅ | 增删 / 隐藏字段后布局自动整体重排，行内不留缺格；字段增删只改 `searchFields.js`（§2.5） |
| ✅ | 展开/收起统一以 **6 个可视** 为阈值：`index >= 6` + 可见数 > 6 成对出现，收起显示前 6 个、第 7 个起收起；可见数 ≤ 6 时入口自动不渲染，无需手工删结构（§2.3） |
| ✅ | `visibleSearchFields` 按 `hiddenKey` 过滤（与表格列 `showField` 同口径）；入参遍历可见字段按 `normalize` 折算，隐藏字段不下发（§2.3–§2.4） |
| ✅ | 第二层容器统一用 `class="search-wrap search-wrap--dynamic"`（左缘 3px 灰竖条 `#909399` 模式标识：灰色 = 已按 6 可视统一优化，主色 = 未统一的历史形态），禁止把容器样式写成行内 `style`（§2.2） |
| ✅ | 搜索按钮后面必须紧跟重置按钮；`resetSearch` 用 `createSearch()` 派生初始值，禁止手写第二份字面量（§2.4） |
| ✅ | 头部 Tab 只写 `label`+`name`，内容为空；切换用 `reload()` 而非 `upData()`（§1.3） |
| ✅ | 所有筛选组件必须加 prefix（按 3.1-3.4 规范），文案由字段配置 `label` 下发 |
| ✅ | 检索条件 input / number 的 placeholder 默认「请输入」+ 字段名（§3.5），选择类维持「全部xx / 请选择xx」 |
| ✅ | 数字组件必须用 `el-input-number` + `controls-position="right"` |
| ✅ | 删除/危险操作必须使用 `this.$confirm()` 二次确认，禁止使用 `el-popconfirm` |
| ✅ | 删除后使用 `splice` 局部删除，不触发表格整页重载 |
| ✅ | 操作结果回调（`handleSuccess`）按 7.3 实现 |
| ✅ | mod 成功后必须通过 `get.get(data.id)` 重新查询后端最新数据并更新行，禁止直接用 `submitData` 覆盖行数据 |
| ✅ | 状态列使用 `el-switch` + `changeStatus` 行内切换 |
| ✅ | 所有字段名使用 camelCase，禁止 snake_case |
| ✅ | 第三层 `el-header` 可选，有按钮时添加，无按钮时省略 |
| ✅ | 左右布局页面的左侧面板必须用 `side-*` 统一 class 与结构（§11），行高由全局 `.el-tree.menu` 提供 |
| ✅ | **列表页必须支持 keep-alive 静默刷新（先分类再落位）**：A 动态表零代码（mixin ④ `scTable.silentRefresh()` 兜底）；B 静态 `:data` 表 / C 手工列表·树·卡片 必须页面级 `refreshOnActivate()`；D 编辑态 / 设计器 / 静态 Mock / 壳 / 登录页显式 `keepAliveRefresh: false` + 理由注释；均按当前页 + 排序 + 已应用条件重拉，不闪 loading / 不清选中 / 不回滚（§12） |
| ✅ | delete 调用使用 `.delete(row.id)`，mod 调用使用 `.put(submitData)` |
| ❌ | 禁止手写多个 `el-row` 按行切检索条件、禁止空 `el-col` 占位、禁止把 `span` 写成 6/12/16/24 来凑行 |
| ❌ | 禁止行间距贴死（漏写 `.search-fields` 的 `row-gap: 10px`） |
| ❌ | 禁止绕过 `searchFields.js` 直接在模板 / `search` 字面量里增删条件（布局、折叠、重置、入参会随之漂移） |
| ❌ | 禁止 `{...this.search}` 直传搜索入参（隐藏字段会泄漏下发，空值口径失控） |
| ❌ | 禁止回退为手写固定行的旧版合并形态；≤2 条件可用配置驱动合并行（见 §2.5 第 5 条，控件必须 v-for 分发） |
| ❌ | 禁止把表格塞进 `el-tab-pane`，或为每个 Tab 复制一份检索区/表格 |
| ❌ | 无按钮时禁止保留空 `el-header`（直接省略即可） |
| ❌ | 禁止使用 `el-input type="number"` 代替 `el-input-number` |
| ❌ | 禁止 mod 成功后直接用 `submitData` / `data` 覆盖行数据（`Object.assign(item, data)`），必须调 `get` 接口重新查询 |
| ❌ | 禁止在 prop / v-model / search 中使用 snake_case 字段名 |
| ❌ | 禁止给左侧面板按业务另起 class 名（如 `group-aside`/`type-aside`/`category-aside`）或在页面内自定义树行高 |
| ❌ | 禁止用 `table.refresh()` / `upData()` / `reload()` 充当静默刷新（会闪 loading、清选中、滚回顶部）；禁止动态表 / 静态表 / 手工列表不落位（切回永远是旧快照）；禁止编辑态页无理由地补自动重拉，也禁止无注释地 `keepAliveRefresh: false` |


---

## 9. save 组件

```html
<save
  v-if="dialog.save"
  ref="saveDialog"
  @success="handleSuccess"
  @closed="dialog.save = false"
></save>
```

- 使用 `v-if` 条件渲染，通过 `dialog.save` 控制显隐
- `@success` 绑定 `handleSuccess` 方法
- `@closed` 将 `dialog.save` 重置为 `false`

---

## 10. 完整示例

- **配置驱动检索区（任意条件数同一形态）**：参见 `demos/search-fields-demo.js` + `demos/index.vue`
- **真实参照（含 hiddenKey 裁剪与入参折算）**：项目内 `src/views/eXproduct/products/manage/index.vue` + 同目录 `searchFields.js`

---

## 11. 左右布局：左侧分类面板（side panel）

当业务存在一个稳定的**分类维度**（标签组→标签、单位类型→单位、部门→人员、商品分组→商品）时，列表页改为**左右布局**：左侧分类面板承担第一层筛选与分类维护，右侧仍是标准列表页。这种形态在项目里已有多个实现（框架侧 `setting/user`、`setting/menu`、`product/group`；业务侧 `baice/wecom/tag`、`baice/organization/manage`），**必须按本节统一**，不得各页自写一套。

### 11.1 结构骨架（强制）

```
el-container                                  ← 根容器（横向）
  ├─ el-aside width="280px" class="side-aside"
  │    └─ el-container direction="vertical"    ← 【强制】显式 vertical
  │         ├─ el-header.side-header            ← 过滤输入（必须）
  │         │    ├─ el-input.side-filter-input
  │         │    └─ el-button-group.side-actions（可选：全部展开/折叠）
  │         ├─ div.side-add-row                 ← 可选：单字段内联新增行
  │         ├─ el-main.nopadding
  │         │    └─ div.side-tree-wrap
  │         │         └─ el-tree.menu.side-tree  ← 【强制】class 含 menu（全局 36px 行高）
  │         │              └─ #default: span.side-node
  │         │                   ├─ span.side-node__name   必须：flex:1 + 省略号
  │         │                   ├─ span.side-node__meta   可选：尾部数量/统计
  │         │                   └─ span.side-node__do     可选：行操作（hover 才显示）
  │         └─ el-footer style="height: 51px;"   ← 可选：面板唯一常驻按钮「新增 xx」
  └─ el-container direction="vertical"           ← 右侧列表区，规范同 §1~§10
```

### 11.2 class 命名（强制统一）

所有页面**必须**使用这套 `side-` 前缀 class，样式块在各页 `<style scoped>` 内**逐字复制**，只允许改注释：

| class | 位置 | 职责 | 关键数值 |
|---|---|---|---|
| `.side-aside` | `el-aside` | 面板底色 + 右分隔线 | `background: var(--el-bg-color); border-right: 1px solid var(--el-border-color-light);` |
| `.side-header` | `el-header` | 过滤行 | `display:flex; align-items:center; gap:6px; padding:0 10px; border-bottom:1px solid var(--el-border-color-light);` |
| `.side-filter-input` | `el-input` | 输入框撑满 | `flex: 1` |
| `.side-add-row` | 内联新增容器 | 可选 | `padding: 10px 15px; border-bottom: 1px solid var(--el-border-color-light);` |
| `.side-tree-wrap` | 树外层容器 | 滚动 + 内边距 | `height:100%; overflow:auto; padding:6px; box-sizing:border-box;` |
| `.side-tree` | `el-tree` | 只补圆角/hover/选中态 | `border-radius:4px; padding-right:4px;`；hover `--el-fill-color-light`；选中 `--el-color-primary-light-9` + 主色字 |
| `.side-node` | 节点内容根 | 横向排版 | `display:flex; align-items:center; flex:1; min-width:0; padding-right:6px; font-size:13px;` |
| `.side-node__name` | 名称 | **主信息优先占位** | `flex:1; min-width:0;` + nowrap/hidden/ellipsis，必须绑定 `:title` |
| `.side-node__meta` | 数量/统计 | 靠右不被压 | `flex-shrink:0; max-width:40%; margin-left:6px; font-size:12px; color:var(--el-text-color-secondary);` + ellipsis |
| `.side-node__do` | 行操作 | hover 才出，不占常驻宽度 | `display:none; margin-left:6px; flex-shrink:0;`；`.side-node:hover .side-node__do{ display:inline-flex; }` |

> **禁止**：① 按业务另起 class（`group-aside` / `type-aside` / `category-aside` 等历史写法已统一为 `side-*`）；② 在页面 `:deep()` 里写 `height: 34px/40px` 等自定义行高——行高只有一个来源，即全局 `src/style/fix.scss` 的 `.el-tree.menu .el-tree-node__content { height: 36px }`，因此 `el-tree` 必须同时带 `menu` 与 `side-tree` 两个 class。

### 11.3 尺寸档位

| 项 | 值 | 说明 |
|---|---|---|
| `el-aside` 宽度 | **280px**（默认） | 与框架 `setting/user` 同源；名称较长可取 320px，多层级/信息密的可取 400px，不出现中间值 |
| 树行高 | **36px** | 全局 `.el-tree.menu` 提供，页面不写 |
| header 高度 | 默认 60px | 不自定义 |
| footer 高度 | 51px（内联） | `<el-footer style="height: 51px;">`，与右侧操作栏同款 |
| 字号 | 名称 13px / 统计 12px | 与列表正文口径一致 |

### 11.4 行为约定

1. **首项「全部」虚拟节点**：需要「不分类」视图时在数据头部插入 `{ id: '', name: '全部xx' }`，它必须：不可拖动（`allow-drag` 返回 false）、不可作为落点（`allow-drop` 返回 false）、不显示行操作（`v-if="data.id !== ''"`）、过滤时恒显。
2. **拖拽排序**：单层分类整行即拖动区，不加句柄 icon；存在行内重命名输入框时 `:draggable` 必须临时置 `false`；`node-drop` 里按新顺序重写 `order`（值大靠前）并 `this.$refs.table.refresh()` 同步右侧。
3. **点击联动**：`node-click` 用 `this.$refs.table.reload(params)`（切分类需清空旧条件，不用 `refresh`）；选中态由 `:current-node-key` + `:highlight-current` 承担，不手写背景 class。
4. **行操作按钮**：一律收在 `.side-node__do`，`size="small" circle` + `icon` + `title`，并 `@click.stop` 防止冒泡触发 `node-click`；按钮多于 3 个时改用下拉，不撑宽面板。
5. **新增入口**：单字段分类可用 `.side-add-row` 内联新增；两个及以上字段必须走 `save.vue` 抽屉（红线 4），左侧不写内联行。
6. **删除分类**：`$confirm` 二次确认，`confirmButtonText` 用 `common.delete`；成功后局部 `splice` 移除节点；若删的是当前选中分类则回退到「全部」并 `reload`；分类下仍有实体时由后端拦截，前端 `$alert` 展示原因。
7. **右侧搜索区**：已由左侧承担的分类维度不再重复出现在右侧筛选条件里（例如左侧已是标签组，右侧就不再放「标签组」下拉）。

### 11.5 完整参考

`demos/side-panel.vue`：左侧面板可复制骨架（模板 + 过滤/拖拽/删除交互 + 统一样式块）。

---

## 12. keep-alive 静默刷新（菜单切回即更新）

> 本节为「菜单切回自动刷新」的**唯一处理方案**，实现 = 全局 mixin `src/mixins/keepAliveRefresh.js` + 表格组件 `scTable.silentRefresh()`。真实参照：动态表零代码（mixin ④ 兜底）、`eXenterprise/industrials/lines/index.vue`（页面级精修）、`eXplatform/order/supervision/index.vue`（手工列表）、`eXproduct/catalogs/manage/index.vue`（树/分类）、`setting/dic/index.vue`（显式退出）。

### 12.1 机制：全局 mixin + scTable.silentRefresh（五重守卫）

layout 的 `router-view` 包在 `<keep-alive :include="keepLiveRoute">` 内，路由守卫 `afterEach` 会把访问过的页面组件名全部入缓存——点回已打开过的菜单只是**唤醒旧实例**，`created` / `mounted` 不重跑，页面停在旧数据快照。

全局 mixin（`src/main.js` 中 `app.mixin(keepAliveRefresh)`）在缓存页 `activated` 时依次过五重守卫：

| # | 守卫 | 行为 |
|---|---|---|
| ① | 仅路由根页面组件 | 按 `$route.matched` 的组件定义比对（兼容已解析组件与 ESM 双形态）；keep-alive 子树内的子组件也会收到 `activated`，在此被排除，**不要在子组件里再写激活刷新** |
| ② | 首次激活跳过 | 实例级 Symbol 标记；初次进入数据已由 `created` / `mounted` 加载，标签页「刷新」重建实例后的首次激活同样跳过，避免双拉 |
| ③ | 页面自带 `activated()` 时跳过 | Options API 钩子合并执行，页面已自行接管激活刷新，mixin 再叠加会双拉 |
| ④ | `keepAliveRefresh: false` 退出 | 仅编辑态页 / 静态现场页使用（清单与写法见 §12.5） |
| ⑤ | 刷新方法按优先级探测 | 见下表；全部落空则保持缓存快照 |

| 优先级 | 方法 | 说明 |
|---|---|---|
| ① | `refreshOnActivate()` | 页面自定义激活刷新策略（最高优先，完全接管；需要联动角标 / 数据源、或不在 scTable 里取数时用） |
| ② | `refreshTable()` | 与列表脚部「刷新」同口径 |
| ③ | `loadList()` | 全站列表页标准取数方法 |
| ④ | `scTable.silentRefresh()` | **兜底**：页面内（含被壳组件包一层的场景）有 scTable 实例时自动静默重取一页 |
| — | 都没有 | 保持缓存快照不刷新（只允许出现在 §12.5 的退出页，否则表现为「切回还是旧数据」） |

**关键结论：动态表页面零代码即可获得静默刷新。** 只要表格是 `scTable` + `:apiObj`（`apiObj.get` 为函数），mixin 的 ④ 级兜底会自动按「当前页码 + 排序 + 已生效参数」重取一页：`findSilentTable` 按组件名 `scTable` + `silentRefresh` 能力探测（ref 叫 `table` / `listTable` / 任意名均可），最多下探两层 `$refs`，覆盖被壳组件包裹的表格。新页面无需再逐页复制刷新代码。

调用结果统一 `.catch(() => {})` 静默降级：刷新失败保留缓存快照展示，不弹错、不影响页面激活。

### 12.2 先分类：四种页面形态与落位（强制）

补刷新前先判形态，**不同形态的落位不同**，不要一律往页面里塞 `refreshOnActivate()`：

| 形态 | 识别特征 | 落位 |
|---|---|---|
| A. 动态 scTable | `<scTable :apiObj="...">`（驼峰 `<scTable>` 与 kebab `:api-obj` 两种写法并存），且 `apiObj.get` 为函数 | **零代码**：靠 mixin ④ 兜底；需联动角标 / 筛选数据源时再补 `refreshOnActivate()`（§12.4.1） |
| B. 静态 `:data` 本地表 | `:data="rows"` + `hide-pagination`，`apiObj` 缺 `get`；页面自行切片分页 | `silentRefresh()` 直接返回 `false` 空转 → **必须页面级** `refreshOnActivate()` 按已生效筛选重算切片（§12.4.3） |
| C. 手工列表 / 树 / 卡片 / 统计面板 | 无 scTable，页面自己 `loadData()` / `loadTree()` / `loadLatest()` 取数 | 取数方法加 `silent = false` 形参 + `refreshOnActivate()`（§12.4.2 / §12.4.4） |
| D. 编辑态 / 设计器 / 静态 Mock / 壳 / 登录 | 有未保存草稿（`el-switch` 直改配置、页脚保存按钮）、装修画布、`beforeRouteLeave` 守卫、本地 mock 报表、路由透传壳、登录页 | **显式退出** `keepAliveRefresh: false` + 注释理由（§12.5），不补刷新 |

### 12.3 静默口径（强制）

「静默」= 只更新数据本身，界面现场全部保留：

- **不闪表格 loading**，不出现骨架 / 空态闪烁；
- **不清选中**（`clearSelection`）、**不重置滚动位置**（`setScrollTop(0)`）；
- **不回第一页**：沿用当前 `page` / `pageSize` / 排序；
- **保留已应用检索条件**（用已生效条件重拉，不是未提交的搜索草稿）；
- **失败保留缓存快照**：不弹错、不清空表格。

> **禁止**直接调 `this.$refs.table.refresh()` / `upData()` / `reload()` 充当静默刷新：`scTable.refresh()` 内部必然 `loading = true` + `clearSelection()` + `setScrollTop(0)`，页面会闪一下并跳回顶部（手动点刷新按钮仍走它们，不受此限）。

### 12.4 实现模板（按形态取用）

#### 12.4.1 动态 scTable：需要联动时写页面级方法

```js
/**
 * keep-alive 切回静默刷新（mixins/keepAliveRefresh 优先级①）
 * 菜单切回本页时其它页面可能已改了数据，按当前页 + 排序 + 已应用条件重拉
 */
async refreshOnActivate() {
	// ① 行派生依赖的主数据先重拉（档期 / 客群 / 区域 / 分类等），否则列文案停在旧缓存
	await this.loadFilterOptions();

	const table = this.$refs.table;
	// ② 正在首查 / 手动刷新时不叠加请求
	if (!table || table.loading) return;

	// ③ 参数对齐 scTable.getData：当前页 + 每页条数 + 排序 + 已应用检索条件
	const params = {
		page: table.currentPage,
		pageSize: table.scPageSize,
		prop: table.prop,
		order: table.order
	};
	this.visibleSearchFields.forEach(field => {
		params[field.paramKey || field.key] = field.normalize(this.search[field.key]);
	});

	// ④ 取数：页面自有包装（queryList）或 apiObj.get 均可
	const res = await this.queryList(params);
	if (!res || res.code !== 200) return; // 静默失败：保留缓存快照

	// ⑤ 只写回数据，不碰 loading / 选中 / 滚动 / 页码
	table.tableData = res.data.records;
	table.total = res.data.total;
}
```

要点：

1. **参数组装对齐 `scTable.getData`**：`page` / `pageSize` / `prop` / `order` 四个键名来自 `src/config/table.js` 的 `request` 配置；检索条件遍历可见字段按 `normalize` 折算（与 `upsearch` 同口径），隐藏字段不下发。
2. **写回位置**：`table.tableData` / `table.total` 是 scTable 的响应式内部数据，**整体替换数组**即可触发渲染；禁止 `splice` 原地改内容（引用不变表格不刷新）。
3. **主数据先于列表**：行派生字段（档期名、客群文案、区域名等）依赖本页缓存，必须先 `loadFilterOptions()` 再取列表。
4. **失败兜底**：取数方法失败分支若会顺手清空 `listTotal` 等计数，需在静默刷新里还原（`this.listTotal = table.total`），表格数据保持不变。
5. **不与保存回调重复刷新**：`handleSuccess`（add → `refresh()` / mod → 单行合并）仍走原逻辑，激活刷新只服务「菜单切回」。
6. **能复用就别手写**：只需重取表格一页时，直接 `return this.$refs.table.silentRefresh();`（已含并发守卫、请求序号收敛、`hidePagination` 处理、`dataChange` 事件）；上面手写版仅用于需先刷主数据 / 改写响应结构 / 表格非 scTable 的场景。

#### 12.4.2 手工列表：取数方法加 `silent` 形参

无 scTable 的页面（手写分页、卡片流、统计面板）由页面自己取数，按同一口径加开关，**其余调用方零改动**（默认 `silent = false` 行为不变）：

```js
/**
 * 取数：silent = true 为菜单切回静默刷新——不置 loading、不清空列表、不弹错，
 * 失败直接返回保留快照；Tab 角标 / 统计在该路径下一并重算
 */
async loadData(silent = false) {
	if (!silent) this.loading = true;
	try {
		const res = await this.$API.trade.orderSupervision.page.get(this.buildParams());
		if (res.code !== 200) {
			if (silent) return; // 静默：错误不动现场
			this.rows = [];
			this.total = 0;
			this.$message.error(res.message);
			return;
		}
		this.rows = res.data.records || [];
		this.total = Number(res.data.total) || 0;
	} finally {
		if (!silent) this.loading = false;
	}
},
// 菜单切回：先刷角标（失败不拦列表），再按当前 Tab + 已生效条件 + 当前页码重拉
refreshOnActivate() {
	this.loadStats().catch(() => {});
	return this.loadData(true);
}
```

> 一次性加载型页面的取数方法同样加 `silent` 形参（如 `loadNotices(silent)`、`loadProfile()`）；页面有抽屉/设计态时先判现场再返回，例如 `if (this.dialog.design || this.dialog.save) return;`（未保存草稿优先）。

#### 12.4.3 静态 `:data` 表：页面级接管

`:data` + `hide-pagination` 的表格没有 `apiObj.get`，`scTable.silentRefresh()` 会直接返回 `false`（静默空转）——这是**最容易被误判为「已覆盖」的漏点**。取数方法同样加 `silent` 形参，重拉后按「已生效筛选 + 当前页」重算切片，不重置页码：

```js
// 静态表（:data + hide-pagination，无 apiObj.get）：必须页面级接管，silentRefresh 在此无效
refreshOnActivate() {
	return this.loadRows(true);
}
```

#### 12.4.4 树 / 分类页：保留选中与展开

左分类 + 右列表、或纯树页重拉时，**必须**沿用当前选中节点并在重绘后恢复展开路径（`el-tree` 换 `treeKey` 重建后自行恢复 `expandedKeys` / `currentKey`，与 `setting/menu` 同范式）：

```js
async loadTree(selectId, silent = false) {
	if (!silent) this.loading = true;
	try {
		const res = await this.$API.product.catalog.tree.get();
		if (!res) return;
		this.treeData = res.data || [];
		this.treeKey += 1; // 强制重建树，展开与选中由下一行恢复
		await this.$nextTick();
		if (selectId) await this.expandToNode(selectId);
	} catch (error) {
		if (!silent) this.$message.error(error.message);
	} finally {
		if (!silent) this.loading = false;
	}
},
// 菜单切回：沿用当前选中节点，不把右侧打回「全部」
refreshOnActivate() {
	return this.loadTree(this.currentId, true);
}
```

### 12.5 显式退出：`keepAliveRefresh: false`（例外，必须写理由）

只有下表中的页面允许不刷新；**每处退出都要写中文理由注释**，后续 Review 以注释为准，禁止无注释地静默退出。

| 类别 | 判定特征 | 为什么必须退出 |
|---|---|---|
| 配置 / 开关类表单页 | `el-switch`、输入项 `@change` 直接改配置，页脚有「保存配置 / 保存当前类型的所有配置项」 | 菜单切回自动重拉会覆盖未保存的修改 |
| 装修设计器 / 页面编辑器 | 画布态 `dialog.design`、未保存草稿、`beforeRouteLeave` 守卫 | 重拉会清掉画布草稿与设计态 |
| 商品 / 内容编辑器 | 富文本 + 多 Tab 草稿、草稿态校验 | 同上 |
| 本地 Mock 静态报表 | 数据来自本地 mock，无后端取数 | 无数据可变、天然 no-op；若目录受「零触碰」测试守卫保护，**保持零改动**，不为了形式统一加标志 |
| 路由透传壳 / 登录页 | 只做二次跳转或纯登录 | 无列表数据可刷 |
| 已有定时轮询的实时监控页 | `setInterval` 轮询 | 激活再拉会与轮询叠加 |

写法（模板统一：`name` 后两行中文注释 + 标志；无 `name` 的插在 `export default {` 之后）：

```js
export default {
	name: 'config',
	// 退出激活刷新（mixins/keepAliveRefresh 守卫④）：本页是可编辑的配置项清单，
	// 开关 / 文本项改完需手动保存，切回菜单自动重拉会覆盖未保存的修改
	keepAliveRefresh: false,
	components: { dicDrawer }
};
```

> 标志只对**路由根组件**生效：写在子组件 / 抽屉 / 列表壳上无效，也不要写。

### 12.6 存量排查口径（补齐全站遗漏）

1. **枚举**：`src/views/**/index.vue` 为排查全集；非 `index.vue` 的业务列表页（`audit.vue`、`list.vue` 等）同样适用本节。
2. **动态表识别别只匹配 `<sc-table`**：仓内大量页面用驼峰 `<scTable>`，属性也有 `:apiObj` 与 `:api-obj` 两种写法，检索 / 正则要同时覆盖（漏判会把动态表误归静态表）。
3. **静态表是最大隐性漏点**：`hide-pagination` + `:data` 的页看似有 scTable、实际 `silentRefresh()` 空转，必须按 §12.4.3 页面级接管。
4. **有未保存草稿的不补刷新**：改判为 §12.5 显式退出，注释写清「重拉会覆盖什么」。
5. **受测试「零触碰」守卫保护的目录不碰**：`git status --porcelain` 断言型测试（如报表模块）会把任何改动判 FAIL；这类目录里的 Mock 静态页保持零改动。
6. **验证**：改动后跑 `node --check`（抽取行首 `<script>` 块检查语法；模板注释里的 `<script>` 片段会误报）+ ESLint + 既有测试；不要用 `refresh()` 顶替静默刷新来「通过检查」。

### 12.7 检查清单

| # | 检查项 |
|---|---|
| 1 | 是否先判形态（A/B/C/D），落位与分类一致（§12.2） |
| 2 | A 类：`:apiObj` 是否绑定了带 `get` 的 api 对象（缺失则 ④ 兜底空转） |
| 3 | B 类：是否页面级 `refreshOnActivate()` 按已生效筛选重算切片（`silentRefresh()` 在此无效） |
| 4 | C 类：取数方法是否有 `silent` 形参，silent 路径不置 loading / 不清空 / 不弹错 |
| 5 | 是否按当前页码 / 排序 / 已应用条件取数（未偷偷回第一页、未使用搜索草稿） |
| 6 | 是否有并发守卫（`table.loading` / `reqSeq` / 方法内提前 return），不与首查、手动刷新叠加 |
| 7 | 失败是否保留快照（不清表、不弹错） |
| 8 | 行派生依赖的主数据、Tab 角标、筛选数据源是否先重拉 |
| 9 | 树 / 分类页是否保留当前选中与展开路径 |
| 10 | 页面自带 `activated()` 时，是否在 activated 内自行接管（否则 mixin 跳过、数据不更新） |
| 11 | D 类是否写了 `keepAliveRefresh: false` + 中文理由注释（§12.5） |
| 12 | 是否误用 `refresh()` / `upData()` / `reload()` 充当静默刷新 |
