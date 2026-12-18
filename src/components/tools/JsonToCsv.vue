
<script setup lang="ts">
import { ref } from 'vue';

const jsonText = ref('');
const csvResult = ref('');
const error = ref('');
const success = ref('');

function clearMessages() {
  error.value = '';
  success.value = '';
}

// CSV 字段转义：处理逗号、双引号和换行符
function escapeCsv(value: unknown): string {
  let text = '';

  if (value === null || value === undefined) {
    text = '';
  } else if (typeof value === 'object') {
    text = JSON.stringify(value);
  } else {
    text = String(value);
  }

  if (/[",\r\n]/.test(text)) {
    return `"${text.replace(/"/g, '""')}"`;
  }

  return text;
}

// 将嵌套对象转换为点分隔字段
function flattenObject(
  obj: Record<string, unknown>,
  prefix = '',
): Record<string, unknown> {
  const result: Record<string, unknown> = {};

  for (const [key, value] of Object.entries(obj)) {
    const path = prefix ? `${prefix}.${key}` : key;

    if (
      value !== null &&
      typeof value === 'object' &&
      !Array.isArray(value)
    ) {
      Object.assign(
        result,
        flattenObject(value as Record<string, unknown>, path),
      );
    } else {
      result[path] = value;
    }
  }

  return result;
}

function convertToCsv() {
  clearMessages();
  csvResult.value = '';

  if (!jsonText.value.trim()) {
    error.value = 'Please enter JSON data first.';
    return;
  }

  try {
    const data = JSON.parse(jsonText.value);

    if (!Array.isArray(data)) {
      error.value = 'JSON data must be an array of objects.';
      return;
    }

    if (data.length === 0) {
      error.value = 'The JSON array is empty.';
      return;
    }

    if (!data.every(item =>
      item !== null &&
      typeof item === 'object' &&
      !Array.isArray(item)
    )) {
      error.value = 'Every array item must be a JSON object.';
      return;
    }

    const rows = data.map(item =>
      flattenObject(item as Record<string, unknown>)
    );

    const columns = [
      ...new Set(rows.flatMap(row => Object.keys(row))),
    ];

    const header = columns.map(escapeCsv).join(',');

    const body = rows.map(row =>
      columns.map(column => escapeCsv(row[column])).join(',')
    );

    csvResult.value = [header, ...body].join('\r\n');
    success.value = `Successfully converted ${data.length} records into CSV.`;
  } catch (e) {
    error.value = e instanceof Error
      ? e.message
      : 'Invalid JSON data.';
  }
}

function loadExample() {
  clearMessages();

  jsonText.value = JSON.stringify([
    {
      id: 1,
      name: 'John',
      email: 'john@example.com',
      age: 25,
      active: true,
      address: {
        city: 'New York',
        country: 'USA',
      },
    },
    {
      id: 2,
      name: 'Jane',
      email: 'jane@example.com',
      age: 28,
      active: false,
      address: {
        city: 'London',
        country: 'UK',
      },
    },
    {
      id: 3,
      name: 'Mike',
      email: 'mike@example.com',
      age: 32,
      active: true,
      address: {
        city: 'Tokyo',
        country: 'Japan',
      },
    },
  ], null, 2);

  csvResult.value = '';
}

function clearAll() {
  jsonText.value = '';
  csvResult.value = '';
  clearMessages();
}

async function copyCsv() {
  clearMessages();

  if (!csvResult.value) {
    error.value = 'Please convert JSON before copying.';
    return;
  }

  try {
    await navigator.clipboard.writeText(csvResult.value);
    success.value = 'CSV copied to clipboard.';
  } catch {
    error.value = 'Unable to access clipboard.';
  }
}

function downloadCsv() {
  clearMessages();

  if (!csvResult.value) {
    error.value = 'Please convert JSON before downloading.';
    return;
  }

  const blob = new Blob(
    ['\uFEFF', csvResult.value],
    { type: 'text/csv;charset=utf-8;' },
  );

  const url = URL.createObjectURL(blob);
  const link = document.createElement('a');

  link.href = url;
  link.download = 'converted-data.csv';
  link.click();

  URL.revokeObjectURL(url);
  success.value = 'CSV file downloaded successfully.';
}
</script>

<template>
  <div class="converter">
    <div class="toolbar">
      <strong>JSON Input</strong>

      <div class="toolbar-actions">
        <button class="button secondary" @click="loadExample">
          Load Example
        </button>

        <button class="button secondary" @click="clearAll">
          Clear
        </button>
      </div>
    </div>

    <textarea
      v-model="jsonText"
      class="json-editor"
      placeholder='Paste a JSON array of objects here...'
      spellcheck="false"
      autocapitalize="off"
      autocomplete="off"
    />

    <div class="actions">
      <button class="button primary" @click="convertToCsv">
        Convert to CSV
      </button>
    </div>

    <div v-if="error" class="message error" role="alert">
      {{ error }}
    </div>

    <div v-if="success" class="message success" role="status">
      {{ success }}
    </div>

    <section v-if="csvResult" class="result-section">
      <div class="result-heading">
        <strong>CSV Result</strong>

        <div class="result-actions">
          <button class="button secondary" @click="copyCsv">
            Copy CSV
          </button>

          <button class="button primary" @click="downloadCsv">
            Download CSV
          </button>
        </div>
      </div>

      <textarea
        class="csv-editor"
        :value="csvResult"
        readonly
        spellcheck="false"
      />
    </section>

    <div class="editor-footer">
      <span>{{ jsonText.length }} characters</span>
      <span>Processed locally in your browser</span>
    </div>
  </div>
</template>

<style scoped>
.converter {
  width: 100%;
}

.toolbar,
.toolbar-actions,
.actions,
.result-heading,
.result-actions,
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
  margin-bottom: 14px;
}

.toolbar strong,
.result-heading strong {
  color: #334155;
  font-size: 14px;
}

.toolbar-actions,
.result-actions {
  flex-wrap: wrap;
  gap: 8px;
}

.json-editor,
.csv-editor {
  display: block;
  width: 100%;
  padding: 18px;
  resize: vertical;
  border: 1px solid #dce2eb;
  border-radius: 10px;
  outline: none;
  background: #0f172a;
  color: #e2e8f0;
  font-family: "SFMono-Regular", Consolas, monospace;
  font-size: 13px;
  line-height: 1.7;
}

.json-editor {
  min-height: 300px;
}

.csv-editor {
  min-height: 180px;
  margin-top: 14px;
  white-space: pre;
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
  font-size: 13px;
  overflow-wrap: anywhere;
}

.error {
  color: #b91c1c;
  background: #fef2f2;
}

.success {
  color: #15803d;
  background: #f0fdf4;
}

.result-section {
  margin-top: 28px;
}

.editor-footer {
  justify-content: space-between;
  flex-wrap: wrap;
  gap: 8px;
  margin-top: 12px;
  color: #94a3b8;
  font-size: 12px;
}

@media (max-width: 600px) {
  .toolbar,
  .result-heading {
    align-items: flex-start;
    flex-direction: column;
  }
}
</style>
