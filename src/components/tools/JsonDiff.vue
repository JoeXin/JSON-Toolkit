
<script setup lang="ts">
import { ref } from 'vue';

type DiffType = 'added' | 'removed' | 'changed';

interface DiffItem {
  path: string;
  type: DiffType;
  oldValue?: unknown;
  newValue?: unknown;
}

const leftJson = ref('');
const rightJson = ref('');
const differences = ref<DiffItem[]>([]);
const error = ref('');
const compared = ref(false);

function formatValue(value: unknown): string {
  if (value === undefined) return 'undefined';
  return JSON.stringify(value, null, 2) ?? String(value);
}

function getType(value: unknown): string {
  if (value === null) return 'null';
  if (Array.isArray(value)) return 'array';
  return typeof value;
}

function compareValues(
  oldValue: unknown,
  newValue: unknown,
  path = '$',
  result: DiffItem[] = [],
) {
  if (Object.is(oldValue, newValue)) return result;

  const oldType = getType(oldValue);
  const newType = getType(newValue);

  if (oldType !== newType || oldValue === null || newValue === null) {
    result.push({
      path,
      type: 'changed',
      oldValue,
      newValue,
    });
    return result;
  }

  if (oldType === 'object' || oldType === 'array') {
    const oldObject = oldValue as Record<string, unknown>;
    const newObject = newValue as Record<string, unknown>;

    const keys = new Set([
      ...Object.keys(oldObject),
      ...Object.keys(newObject),
    ]);

    for (const key of keys) {
      const childPath = Array.isArray(oldValue)
        ? `${path}[${key}]`
        : `${path}.${key}`;

      const oldHasKey = Object.prototype.hasOwnProperty.call(oldObject, key);
      const newHasKey = Object.prototype.hasOwnProperty.call(newObject, key);

      if (!oldHasKey) {
        result.push({
          path: childPath,
          type: 'added',
          newValue: newObject[key],
        });
      } else if (!newHasKey) {
        result.push({
          path: childPath,
          type: 'removed',
          oldValue: oldObject[key],
        });
      } else {
        compareValues(oldObject[key], newObject[key], childPath, result);
      }
    }

    return result;
  }

  result.push({
    path,
    type: 'changed',
    oldValue,
    newValue,
  });

  return result;
}

function compareJson() {
  error.value = '';
  compared.value = false;
  differences.value = [];

  if (!leftJson.value.trim() || !rightJson.value.trim()) {
    error.value = 'Please enter JSON data in both editors.';
    return;
  }

  try {
    const oldData = JSON.parse(leftJson.value);
    const newData = JSON.parse(rightJson.value);

    differences.value = compareValues(oldData, newData);
    compared.value = true;
  } catch (e) {
    error.value = e instanceof Error
      ? e.message
      : 'Invalid JSON syntax. Please check your input.';
  }
}

function loadExample() {
  leftJson.value = JSON.stringify({
    name: 'John',
    age: 25,
    city: 'New York',
    active: true,
    skills: ['JavaScript', 'Vue'],
  }, null, 2);

  rightJson.value = JSON.stringify({
    name: 'John',
    age: 26,
    city: 'Seattle',
    active: true,
    email: 'john@example.com',
    skills: ['JavaScript', 'TypeScript'],
  }, null, 2);

  differences.value = [];
  error.value = '';
  compared.value = false;
}

function clearAll() {
  leftJson.value = '';
  rightJson.value = '';
  differences.value = [];
  error.value = '';
  compared.value = false;
}

const addedCount = () =>
  differences.value.filter(item => item.type === 'added').length;

const removedCount = () =>
  differences.value.filter(item => item.type === 'removed').length;

const changedCount = () =>
  differences.value.filter(item => item.type === 'changed').length;
</script>

<template>
  <div class="diff-tool">
    <div class="toolbar">
      <strong>Compare JSON</strong>

      <div class="toolbar-actions">
        <button class="button secondary" @click="loadExample">
          Load Example
        </button>
        <button class="button secondary" @click="clearAll">
          Clear
        </button>
      </div>
    </div>

    <div class="editors">
      <div class="editor-column">
        <label for="old-json">Original JSON</label>
        <textarea
          id="old-json"
          v-model="leftJson"
          class="json-editor"
          placeholder="Paste original JSON here..."
          spellcheck="false"
        />
      </div>

      <div class="editor-column">
        <label for="new-json">Updated JSON</label>
        <textarea
          id="new-json"
          v-model="rightJson"
          class="json-editor"
          placeholder="Paste updated JSON here..."
          spellcheck="false"
        />
      </div>
    </div>

    <div class="actions">
      <button class="button primary" @click="compareJson">
        Compare JSON
      </button>
    </div>

    <div v-if="error" class="message error" role="alert">
      {{ error }}
    </div>

    <section v-if="compared" class="results">
      <div class="result-heading">
        <strong>Comparison Results</strong>
        <span v-if="differences.length === 0" class="no-diff">
          No differences found
        </span>
      </div>

      <div v-if="differences.length > 0" class="summary">
        <span class="added">+ {{ addedCount() }} Added</span>
        <span class="removed">− {{ removedCount() }} Removed</span>
        <span class="changed">~ {{ changedCount() }} Changed</span>
      </div>

      <div v-if="differences.length > 0" class="diff-list">
        <div
          v-for="(item, index) in differences"
          :key="index"
          class="diff-item"
          :class="item.type"
        >
          <div class="diff-path">
            <span class="type-label">{{ item.type }}</span>
            <code>{{ item.path }}</code>
          </div>

          <div v-if="item.type !== 'added'" class="diff-value old-value">
            <span>Original</span>
            <pre>{{ formatValue(item.oldValue) }}</pre>
          </div>

          <div v-if="item.type !== 'removed'" class="diff-value new-value">
            <span>Updated</span>
            <pre>{{ formatValue(item.newValue) }}</pre>
          </div>
        </div>
      </div>
    </section>

    <div class="editor-footer">
      <span>Compare two JSON documents</span>
      <span>Processed locally in your browser</span>
    </div>
  </div>
</template>

<style scoped>
.diff-tool {
  width: 100%;
}

.toolbar,
.toolbar-actions,
.actions,
.result-heading,
.summary,
.diff-path,
.editor-footer {
  display: flex;
  align-items: center;
}

.toolbar,
.result-heading {
  justify-content: space-between;
  flex-wrap: wrap;
  gap: 12px;
}

.toolbar {
  margin-bottom: 16px;
}

.toolbar strong,
.result-heading strong {
  color: #334155;
  font-size: 14px;
}

.toolbar-actions {
  gap: 8px;
}

.editors {
  display: grid;
  grid-template-columns: repeat(2, minmax(0, 1fr));
  gap: 16px;
}

.editor-column label {
  display: block;
  margin-bottom: 10px;
  color: #475569;
  font-size: 13px;
  font-weight: 650;
}

.json-editor {
  display: block;
  width: 100%;
  min-height: 300px;
  padding: 16px;
  resize: vertical;
  border: 1px solid #dce2eb;
  border-radius: 9px;
  outline: none;
  background: #0f172a;
  color: #e2e8f0;
  font-family: "SFMono-Regular", Consolas, monospace;
  font-size: 13px;
  line-height: 1.7;
}

.json-editor:focus {
  border-color: #3b82f6;
}

.actions {
  margin-top: 16px;
}

.button {
  padding: 10px 16px;
  border: 1px solid #dce2eb;
  border-radius: 7px;
  background: white;
  color: #334155;
  font-size: 13px;
  font-weight: 600;
  cursor: pointer;
}

.button:hover {
  background: #f1f5f9;
}

.button.primary {
  border-color: #2563eb;
  background: #2563eb;
  color: white;
}

.button.primary:hover {
  background: #1d4ed8;
}

.message {
  margin-top: 14px;
  padding: 12px 14px;
  border-radius: 7px;
  color: #b91c1c;
  background: #fef2f2;
  font-size: 13px;
  overflow-wrap: anywhere;
}

.results {
  margin-top: 28px;
}

.no-diff {
  color: #15803d;
  font-size: 13px;
}

.summary {
  flex-wrap: wrap;
  gap: 16px;
  margin: 16px 0;
  font-size: 13px;
  font-weight: 650;
}

.added {
  color: #15803d;
}

.removed {
  color: #dc2626;
}

.changed {
  color: #d97706;
}

.diff-list {
  display: grid;
  gap: 12px;
}

.diff-item {
  padding: 14px;
  border: 1px solid #e8edf3;
  border-radius: 8px;
  background: #fafbfc;
}

.diff-path {
  flex-wrap: wrap;
  gap: 10px;
  margin-bottom: 12px;
}

.type-label {
  font-size: 11px;
  font-weight: 750;
  text-transform: uppercase;
}

.diff-item.added .type-label {
  color: #15803d;
}

.diff-item.removed .type-label {
  color: #dc2626;
}

.diff-item.changed .type-label {
  color: #d97706;
}

.diff-path code {
  color: #334155;
  font-size: 12px;
  overflow-wrap: anywhere;
}

.diff-value {
  margin-top: 10px;
}

.diff-value > span {
  display: block;
  margin-bottom: 6px;
  color: #64748b;
  font-size: 11px;
}

.diff-value pre {
  margin: 0;
  padding: 10px;
  border-radius: 6px;
  background: white;
  color: #334155;
  font-size: 12px;
  white-space: pre-wrap;
  overflow-wrap: anywhere;
}

.old-value pre {
  border-left: 3px solid #ef4444;
}

.new-value pre {
  border-left: 3px solid #22c55e;
}

.editor-footer {
  justify-content: space-between;
  flex-wrap: wrap;
  gap: 8px;
  margin-top: 16px;
  color: #94a3b8;
  font-size: 12px;
}

@media (max-width: 700px) {
  .editors {
    grid-template-columns: 1fr;
  }

  .json-editor {
    min-height: 240px;
  }
}
</style>
