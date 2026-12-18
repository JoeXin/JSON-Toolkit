
<script setup lang="ts">
import { computed, ref } from 'vue';

const jsonText = ref('');
const result = ref('');
const error = ref('');
const success = ref('');

const originalSize = computed(() => jsonText.value.length);
const compressedSize = computed(() => result.value.length);

const savedPercent = computed(() => {
  if (!originalSize.value || !result.value) return '0';
  return (
    ((originalSize.value - compressedSize.value) / originalSize.value) * 100
  ).toFixed(1);
});

function clearMessages() {
  error.value = '';
  success.value = '';
}

function minifyJson() {
  clearMessages();
  result.value = '';

  if (!jsonText.value.trim()) {
    error.value = 'Please enter some JSON data first.';
    return;
  }

  try {
    const parsed = JSON.parse(jsonText.value);
    result.value = JSON.stringify(parsed);
    success.value = 'JSON minified successfully.';
  } catch (e) {
    error.value = e instanceof Error ? e.message : 'Invalid JSON format.';
  }
}

function loadExample() {
  clearMessages();
  result.value = '';

  jsonText.value = JSON.stringify(
    {
      name: 'JSON Toolkit',
      version: '1.0.0',
      description: 'Free online JSON tools for developers',
      features: ['Format', 'Validate', 'Minify'],
      active: true,
    },
    null,
    4,
  );
}

function clearJson() {
  jsonText.value = '';
  result.value = '';
  clearMessages();
}

async function copyResult() {
  clearMessages();

  if (!result.value) {
    error.value = 'Please minify JSON before copying.';
    return;
  }

  try {
    await navigator.clipboard.writeText(result.value);
    success.value = 'Compressed JSON copied to clipboard.';
  } catch {
    error.value = 'Unable to access clipboard. Please copy manually.';
  }
}
</script>

<template>
  <div class="minifier">
    <div class="toolbar">
      <span class="toolbar-title">JSON Input</span>

      <div class="toolbar-actions">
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
      placeholder='Paste your JSON here...'
      spellcheck="false"
      autocapitalize="off"
      autocomplete="off"
    />

    <div class="actions">
      <button class="button primary" @click="minifyJson">
        Minify JSON
      </button>
    </div>

    <div v-if="error" class="message error" role="alert">
      {{ error }}
    </div>

    <div v-if="success" class="message success" role="status">
      {{ success }}
    </div>

    <div v-if="result" class="result-section">
      <div class="result-heading">
        <strong>Compressed JSON</strong>
        <button class="button secondary" @click="copyResult">
          Copy Result
        </button>
      </div>

      <textarea
        class="json-editor result-editor"
        :value="result"
        readonly
        spellcheck="false"
      />

      <div class="stats">
        <div class="stat">
          <span>Original size</span>
          <strong>{{ originalSize.toLocaleString() }} characters</strong>
        </div>

        <div class="stat">
          <span>Compressed size</span>
          <strong>{{ compressedSize.toLocaleString() }} characters</strong>
        </div>

        <div class="stat">
          <span>Space saved</span>
          <strong>{{ savedPercent }}%</strong>
        </div>
      </div>
    </div>

    <div class="editor-footer">
      <span>{{ originalSize.toLocaleString() }} characters</span>
      <span>Processed locally in your browser</span>
    </div>
  </div>
</template>

<style scoped>
.minifier {
  width: 100%;
}

.toolbar,
.toolbar-actions,
.actions,
.result-heading,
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

.toolbar-title {
  color: #334155;
  font-size: 14px;
  font-weight: 650;
}

.toolbar-actions {
  gap: 8px;
}

.json-editor {
  display: block;
  width: 100%;
  min-height: 300px;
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
}

.result-editor {
  min-height: 130px;
  margin-top: 14px;
  overflow-wrap: anywhere;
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

.result-heading strong {
  color: #334155;
  font-size: 14px;
}

.stats {
  display: grid;
  grid-template-columns: repeat(3, minmax(0, 1fr));
  gap: 12px;
  margin-top: 14px;
}

.stat {
  padding: 14px;
  border: 1px solid #e8edf3;
  border-radius: 8px;
}

.stat span,
.stat strong {
  display: block;
}

.stat span {
  margin-bottom: 8px;
  color: #94a3b8;
  font-size: 11px;
}

.stat strong {
  color: #334155;
  font-size: 14px;
  overflow-wrap: anywhere;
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
  .stats {
    grid-template-columns: 1fr;
  }
}
</style>
