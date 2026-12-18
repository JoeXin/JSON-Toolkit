
<script setup lang="ts">
import { ref } from 'vue';

const jsonText = ref('');
const indent = ref('2');
const error = ref('');
const success = ref('');

const sampleJson = {
  name: 'JSON Toolkit',
  version: '1.0.0',
  description: 'Free online JSON tools',
  features: ['Format', 'Validate', 'Minify'],
  active: true,
};

function clearMessages() {
  error.value = '';
  success.value = '';
}

function formatJson() {
  clearMessages();

  if (!jsonText.value.trim()) {
    error.value = 'Please enter some JSON data first.';
    return;
  }

  try {
    const parsed = JSON.parse(jsonText.value);
    jsonText.value = JSON.stringify(parsed, null, Number(indent.value));
    success.value = 'JSON formatted successfully.';
  } catch (e) {
    error.value = e instanceof Error ? e.message : 'Invalid JSON format.';
  }
}

function minifyJson() {
  clearMessages();

  if (!jsonText.value.trim()) {
    error.value = 'Please enter some JSON data first.';
    return;
  }

  try {
    const parsed = JSON.parse(jsonText.value);
    jsonText.value = JSON.stringify(parsed);
    success.value = 'JSON minified successfully.';
  } catch (e) {
    error.value = e instanceof Error ? e.message : 'Invalid JSON format.';
  }
}

function loadExample() {
  clearMessages();
  jsonText.value = JSON.stringify(sampleJson, null, 2);
}

function clearJson() {
  jsonText.value = '';
  clearMessages();
}

async function copyJson() {
  clearMessages();

  if (!jsonText.value) {
    error.value = 'There is no JSON content to copy.';
    return;
  }

  try {
    await navigator.clipboard.writeText(jsonText.value);
    success.value = 'Copied to clipboard.';
  } catch {
    error.value = 'Unable to access clipboard. Please copy manually.';
  }
}
</script>

<template>
  <div class="formatter">
    <div class="toolbar">
      <div class="toolbar-left">
        <label for="indent">Indent:</label>
        <select id="indent" v-model="indent">
          <option value="2">2 spaces</option>
          <option value="4">4 spaces</option>
        </select>
      </div>

      <div class="toolbar-right">
        <button class="button secondary" @click="loadExample">
          Load Example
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
      <button class="button primary" @click="formatJson">
        Format JSON
      </button>
      <button class="button secondary" @click="minifyJson">
        Minify JSON
      </button>
      <button class="button secondary" @click="copyJson">
        Copy
      </button>
    </div>

    <div v-if="error" class="message error">
      {{ error }}
    </div>

    <div v-if="success" class="message success">
      {{ success }}
    </div>

    <div class="editor-footer">
      <span>{{ jsonText.length }} characters</span>
      <span>Processed locally in your browser</span>
    </div>
  </div>
</template>

<style scoped>
.formatter {
  width: 100%;
}

.toolbar,
.toolbar-left,
.toolbar-right,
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

.toolbar-left {
  gap: 10px;
  color: #64748b;
  font-size: 13px;
}

.toolbar select {
  padding: 8px 12px;
  border: 1px solid #dce2eb;
  border-radius: 6px;
  color: #334155;
  background: white;
}

.toolbar-right {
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
  tab-size: 2;
}

.json-editor:focus {
  border-color: #3b82f6;
  box-shadow: 0 0 0 3px #3b82f61a;
}

.json-editor::placeholder {
  color: #64748b;
}

.actions {
  flex-wrap: wrap;
  gap: 10px;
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
