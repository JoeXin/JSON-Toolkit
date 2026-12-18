
<script setup lang="ts">
import { ref } from 'vue';

const jsonText = ref('');
const error = ref('');
const success = ref('');
const result = ref<'valid' | 'invalid' | ''>('');

function validateJson() {
  error.value = '';
  success.value = '';
  result.value = '';

  if (!jsonText.value.trim()) {
    error.value = 'Please enter some JSON data first.';
    return;
  }

  try {
    JSON.parse(jsonText.value);

    result.value = 'valid';
    success.value = 'Valid JSON! Your JSON syntax is correct.';
  } catch (e) {
    result.value = 'invalid';

    const message = e instanceof Error
      ? e.message
      : 'Invalid JSON syntax.';

    const positionMatch = message.match(/position\s+(\d+)/i);
    const lineColumnMatch = message.match(/line\s+(\d+)\s+column\s+(\d+)/i);

    let location = '';

    if (lineColumnMatch) {
      location = `Line ${lineColumnMatch[1]}, Column ${lineColumnMatch[2]}`;
    } else if (positionMatch) {
      const position = Number(positionMatch[1]);
      const beforeError = jsonText.value.slice(0, position);
      const lines = beforeError.split('\n');

      location = `Line ${lines.length}, Column ${lines[lines.length - 1].length + 1}`;
    }

    error.value = location
      ? `${location}: ${message}`
      : message;
  }
}

function loadExample() {
  jsonText.value = `{
  "name": "JSON Toolkit",
  "version": "1.0.0",
  "features": ["Format", "Validate", "Minify"],
  "active": true
}`;

  error.value = '';
  success.value = '';
  result.value = '';
}

function loadInvalidExample() {
  jsonText.value = `{
  "name": "JSON Toolkit",
  "version": ,
  "active": true
}`;

  error.value = '';
  success.value = '';
  result.value = '';
}

function clearJson() {
  jsonText.value = '';
  error.value = '';
  success.value = '';
  result.value = '';
}
</script>

<template>
  <div class="validator">
    <div class="toolbar">
      <div class="toolbar-title">
        JSON Input
      </div>

      <div class="toolbar-actions">
        <button class="button secondary" @click="loadExample">
          Valid Example
        </button>

        <button class="button secondary" @click="loadInvalidExample">
          Invalid Example
        </button>

        <button class="button secondary" @click="clearJson">
          Clear
        </button>
      </div>
    </div>

    <textarea
      v-model="jsonText"
      class="json-editor"
      placeholder='Paste your JSON here...

Example:
{"name":"John","age":25}'
      spellcheck="false"
      autocapitalize="off"
      autocomplete="off"
    />

    <div class="actions">
      <button class="button primary" @click="validateJson">
        Validate JSON
      </button>
    </div>

    <div
      v-if="result === 'valid'"
      class="message success"
      role="status"
    >
      <strong>✓ Valid JSON</strong>
      <p>{{ success }}</p>
    </div>

    <div
      v-if="result === 'invalid' || (error && !result)"
      class="message error"
      role="alert"
    >
      <strong>✕ Invalid JSON</strong>
      <p>{{ error }}</p>
    </div>

    <div class="editor-footer">
      <span>{{ jsonText.length }} characters</span>
      <span>Processed locally in your browser</span>
    </div>
  </div>
</template>

<style scoped>
.validator {
  width: 100%;
}

.toolbar,
.toolbar-actions,
.actions,
.editor-footer {
  display: flex;
  align-items: center;
}

.toolbar {
  justify-content: space-between;
  flex-wrap: wrap;
  gap: 12px;
  margin-bottom: 14px;
}

.toolbar-title {
  color: #334155;
  font-size: 14px;
  font-weight: 650;
}

.toolbar-actions {
  flex-wrap: wrap;
  gap: 8px;
}

.json-editor {
  display: block;
  width: 100%;
  min-height: 360px;
  padding: 18px;
  resize: vertical;
  border: 1px solid #dce2eb;
  border-radius: 10px;
  outline: none;
  background: #0f172a;
  color: #e2e8f0;
  font-family: "SFMono-Regular", Consolas, monospace;
  font-size: 14px;
  line-height: 1.7;
}

.json-editor:focus {
  border-color: #3b82f6;
  box-shadow: 0 0 0 3px #3b82f61a;
}

.json-editor::placeholder {
  color: #64748b;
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
  margin-top: 16px;
  padding: 14px;
  border-radius: 8px;
  font-size: 13px;
  overflow-wrap: anywhere;
}

.message p {
  margin: 6px 0 0;
  line-height: 1.6;
}

.success {
  color: #15803d;
  background: #f0fdf4;
}

.error {
  color: #b91c1c;
  background: #fef2f2;
}

.editor-footer {
  justify-content: space-between;
  flex-wrap: wrap;
  gap: 8px;
  margin-top: 12px;
  color: #94a3b8;
  font-size: 12px;
}

@media (max-width: 480px) {
  .toolbar {
    align-items: flex-start;
    flex-direction: column;
  }

  .json-editor {
    min-height: 300px;
  }
}
</style>
