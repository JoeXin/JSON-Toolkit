
<script setup lang="ts">
import { computed, ref } from 'vue';

interface TreeNode {
  key: string;
  value: unknown;
  path: string;
  depth: number;
}

const jsonText = ref('');
const parsedData = ref<unknown>(null);
const error = ref('');
const success = ref('');
const expandedPaths = ref<Set<string>>(new Set());

const isContainer = (value: unknown) =>
  value !== null && typeof value === 'object';

const getType = (value: unknown) => {
  if (value === null) return 'null';
  if (Array.isArray(value)) return 'array';
  if (typeof value === 'object') return 'object';
  return typeof value;
};

const getChildren = (value: unknown): TreeNode[] => {
  if (Array.isArray(value)) {
    return value.map((item, index) => ({
      key: `[${index}]`,
      value: item,
      path: String(index),
      depth: 0,
    }));
  }

  if (value !== null && typeof value === 'object') {
    return Object.entries(value).map(([key, item]) => ({
      key,
      value: item,
      path: key,
      depth: 0,
    }));
  }

  return [];
};

const countNodes = (value: unknown): number => {
  if (!isContainer(value)) return 1;

  const children = getChildren(value);
  return 1 + children.reduce(
    (total, child) => total + countNodes(child.value),
    0
  );
};

const nodeCount = computed(() =>
  parsedData.value === null ? 0 : countNodes(parsedData.value)
);

const expandAllPaths = (
  value: unknown,
  path = '$',
  result = new Set<string>()
) => {
  if (!isContainer(value)) return result;

  result.add(path);

  for (const child of getChildren(value)) {
    const childPath = Array.isArray(value)
      ? `${path}[${child.path}]`
      : `${path}.${child.path}`;

    expandAllPaths(child.value, childPath, result);
  }

  return result;
};

const convert = () => {
  error.value = '';
  success.value = '';

  if (!jsonText.value.trim()) {
    error.value = 'Please enter JSON data.';
    parsedData.value = null;
    return;
  }

  try {
    parsedData.value = JSON.parse(jsonText.value);
    expandedPaths.value = new Set(['$']);
    success.value = 'JSON successfully parsed.';
  } catch (err) {
    parsedData.value = null;
    error.value =
      err instanceof Error ? err.message : 'Invalid JSON data.';
  }
};

const toggleNode = (path: string) => {
  const next = new Set(expandedPaths.value);

  if (next.has(path)) {
    next.delete(path);
  } else {
    next.add(path);
  }

  expandedPaths.value = next;
};

const expandAll = () => {
  if (parsedData.value !== null) {
    expandedPaths.value = expandAllPaths(parsedData.value);
  }
};

const collapseAll = () => {
  expandedPaths.value = new Set();
};

const loadExample = () => {
  jsonText.value = JSON.stringify(
    {
      name: 'JSON Toolkit',
      version: 1,
      active: true,
      settings: {
        theme: 'light',
        language: 'en',
      },
      features: ['Format', 'Validate', 'Minify'],
      users: [
        { id: 1, name: 'John', role: 'admin' },
        { id: 2, name: 'Jane', role: 'user' },
      ],
    },
    null,
    2
  );

  convert();
};

const clearAll = () => {
  jsonText.value = '';
  parsedData.value = null;
  error.value = '';
  success.value = '';
  expandedPaths.value = new Set();
};

const copyJson = async () => {
  try {
    await navigator.clipboard.writeText(
      JSON.stringify(parsedData.value, null, 2)
    );
    success.value = 'JSON copied to clipboard.';
  } catch {
    error.value = 'Failed to copy JSON.';
  }
};
</script>

<template>
  <div class="tool-container">
    <div class="tool-header">
      <div>
        <h2>JSON Tree Viewer</h2>
        <p>Explore nested JSON data in an interactive tree view.</p>
      </div>

      <div class="header-actions">
        <button class="btn-secondary" @click="loadExample">
          Load Example
        </button>
        <button class="btn-secondary" @click="clearAll">
          Clear
        </button>
      </div>
    </div>

    <div class="input-panel">
      <div class="panel-title">JSON Input</div>
      <textarea
        v-model="jsonText"
        placeholder="Paste your JSON data here..."
        spellcheck="false"
      ></textarea>

      <button class="btn-primary" @click="convert">
        View JSON Tree
      </button>
    </div>

    <div v-if="error" class="message error-message">
      {{ error }}
    </div>

    <div v-if="success" class="message success-message">
      {{ success }}
    </div>

    <div v-if="parsedData !== null" class="tree-panel">
      <div class="tree-header">
        <div class="tree-info">
          <strong>Tree View</strong>
          <span>{{ nodeCount }} nodes</span>
        </div>

        <div class="tree-actions">
          <button class="btn-secondary" @click="expandAll">
            Expand All
          </button>
          <button class="btn-secondary" @click="collapseAll">
            Collapse All
          </button>
          <button class="btn-secondary" @click="copyJson">
            Copy JSON
          </button>
        </div>
      </div>

      <div class="tree-content">
        <TreeNode
          :node-key="'root'"
          :value="parsedData"
          :path="'$'"
          :expanded-paths="expandedPaths"
          :on-toggle="toggleNode"
          :depth="0"
        />
      </div>
    </div>

    <div class="privacy-note">
      🔒 All processing happens locally in your browser. Your data is never uploaded.
    </div>
  </div>
</template>

<script lang="ts">
import { defineComponent, h, type PropType } from 'vue';

const TreeNode = defineComponent({
  name: 'TreeNode',
  props: {
    nodeKey: { type: String, required: true },
    value: { type: null as unknown as PropType<unknown>, required: true },
    path: { type: String, required: true },
    depth: { type: Number, default: 0 },
    expandedPaths: {
      type: Object as PropType<Set<string>>,
      required: true,
    },
    onToggle: {
      type: Function as PropType<(path: string) => void>,
      required: true,
    },
  },
  setup(props) {
    return () => {
      const value = props.value;
      const isArray = Array.isArray(value);
      const isObject =
        value !== null && typeof value === 'object' && !isArray;
      const isContainer = isArray || isObject;

      const children = isArray
        ? value.map((item, index) => ({
            key: `[${index}]`,
            value: item,
            path: `${props.path}[${index}]`,
          }))
        : isObject
          ? Object.entries(value as Record<string, unknown>).map(
              ([key, item]) => ({
                key,
                value: item,
                path: `${props.path}.${key}`,
              })
            )
          : [];

      const expanded = props.expandedPaths.has(props.path);

      const valueType =
        value === null
          ? 'null'
          : isArray
            ? 'array'
            : isObject
              ? 'object'
              : typeof value;

      const preview = isArray
        ? `Array(${value.length})`
        : isObject
          ? `Object(${children.length})`
          : value === null
            ? 'null'
            : typeof value === 'string'
              ? `"${value}"`
              : String(value);

      return h('div', { class: 'tree-node' }, [
        h(
          'div',
          {
            class: 'tree-row',
            style: { paddingLeft: `${props.depth * 20}px` },
          },
          [
            isContainer
              ? h(
                  'button',
                  {
                    class: 'toggle-button',
                    onClick: () => props.onToggle(props.path),
                  },
                  expanded ? '▼' : '▶'
                )
              : h('span', { class: 'toggle-placeholder' }, '·'),

            h('span', { class: 'node-key' }, props.nodeKey),
            h('span', { class: 'node-colon' }, ':'),
            h('span', { class: `node-value type-${valueType}` }, preview),
            isContainer
              ? h(
                  'span',
                  { class: 'node-count' },
                  expanded ? '' : ` ${children.length} items`
                )
              : null,
          ]
        ),

        isContainer && expanded
          ? h(
              'div',
              { class: 'tree-children' },
              children.map((child) =>
                h(TreeNode, {
                  nodeKey: child.key,
                  value: child.value,
                  path: child.path,
                  depth: props.depth + 1,
                  expandedPaths: props.expandedPaths,
                  onToggle: props.onToggle,
                })
              )
            )
          : null,
      ]);
    };
  },
});
</script>

<style scoped>
.tool-container {
  padding: 24px;
  margin-bottom: 32px;
  background: #fff;
  border: 1px solid #e5e7eb;
  border-radius: 12px;
}

.tool-header,
.tree-header,
.tree-info,
.header-actions,
.tree-actions {
  display: flex;
  align-items: center;
  justify-content: space-between;
}

.tool-header {
  margin-bottom: 20px;
  gap: 16px;
}

.tool-header h2 {
  margin: 0 0 6px;
  font-size: 20px;
}

.tool-header p {
  margin: 0;
  color: #64748b;
  font-size: 14px;
}

.header-actions,
.tree-actions {
  gap: 8px;
}

.input-panel,
.tree-panel {
  border: 1px solid #e2e8f0;
  border-radius: 8px;
  overflow: hidden;
}

.panel-title,
.tree-header {
  padding: 12px 14px;
  background: #f8fafc;
  border-bottom: 1px solid #e2e8f0;
  font-size: 14px;
  font-weight: 600;
}

textarea {
  display: block;
  width: 100%;
  min-height: 220px;
  padding: 16px;
  border: none;
  outline: none;
  resize: vertical;
  font-family: "SFMono-Regular", Consolas, monospace;
  font-size: 13px;
  line-height: 1.6;
}

.input-panel > button {
  margin: 0 16px 16px;
}

button {
  padding: 9px 14px;
  border: 1px solid #dbe2ea;
  border-radius: 6px;
  background: #fff;
  color: #334155;
  font-size: 13px;
  cursor: pointer;
}

.btn-primary {
  background: #2563eb;
  border-color: #2563eb;
  color: #fff;
}

.btn-secondary:hover {
  background: #f8fafc;
}

.tree-panel {
  margin-top: 20px;
}

.tree-info {
  justify-content: flex-start;
  gap: 12px;
}

.tree-info span,
.node-count {
  color: #94a3b8;
  font-size: 12px;
  font-weight: 400;
}

.tree-content {
  padding: 16px;
  overflow-x: auto;
  font-family: "SFMono-Regular", Consolas, monospace;
  font-size: 13px;
}

.tree-row {
  display: flex;
  align-items: center;
  min-height: 28px;
  gap: 8px;
  white-space: nowrap;
}

.toggle-button {
  width: 20px;
  padding: 0;
  border: none;
  background: transparent;
  color: #64748b;
}

.toggle-placeholder {
  width: 20px;
  text-align: center;
  color: #cbd5e1;
}

.node-key {
  color: #2563eb;
}

.node-colon {
  color: #94a3b8;
}

.type-string {
  color: #16a34a;
}

.type-number {
  color: #d97706;
}

.type-boolean {
  color: #9333ea;
}

.type-null {
  color: #94a3b8;
}

.type-object,
.type-array {
  color: #475569;
}

.message {
  margin-top: 14px;
  padding: 12px 14px;
  border-radius: 6px;
  font-size: 13px;
}

.error-message {
  color: #b91c1c;
  background: #fef2f2;
}

.success-message {
  color: #15803d;
  background: #f0fdf4;
}

.privacy-note {
  margin-top: 20px;
  color: #64748b;
  font-size: 12px;
}

@media (max-width: 768px) {
  .tool-container {
    padding: 16px;
  }

  .tool-header {
    align-items: flex-start;
    flex-direction: column;
  }

  .tree-header {
    align-items: flex-start;
    flex-direction: column;
    gap: 12px;
  }

  .tree-actions {
    flex-wrap: wrap;
  }
}
</style>
