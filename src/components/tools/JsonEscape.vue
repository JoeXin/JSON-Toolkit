
<script setup lang="ts">
import { ref } from 'vue';

const inputText = ref('');
const outputText = ref('');
const error = ref('');
const success = ref('');

const escapeJson = () => {
  error.value = '';
  success.value = '';
  outputText.value = '';

  if (!inputText.value.trim()) {
    error.value = 'Please enter JSON data.';
    return;
  }

  try {
    const parsed = JSON.parse(inputText.value);
    outputText.value = JSON.stringify(JSON.stringify(parsed));
    success.value = 'JSON successfully escaped.';
  } catch (err) {
    error.value =
      err instanceof Error ? err.message : 'Invalid JSON data.';
  }
};

const unescapeJson = () => {
  error.value = '';
  success.value = '';
  outputText.value = '';

  if (!inputText.value.trim()) {
    error.value = 'Please enter escaped JSON data.';
    return;
  }

  try {
    const parsed = JSON.parse(inputText.value);

    if (typeof parsed !== 'string') {
      error.value = 'Input must be a JSON-encoded string.';
      return;
    }

    const unescaped = JSON.parse(parsed);
    outputText.value = JSON.stringify(unescaped, null, 2);
    success.value = 'JSON successfully unescaped.';
  } catch (err) {
    error.value =
      err instanceof Error
        ? err.message
        : 'Invalid escaped JSON data.';
  }
};

const loadEscapeExample = () => {
  inputText.value = JSON.stringify(
    {
      name: 'JSON Toolkit',
      message: 'Hello "World"!',
      path: 'C:\\Users\\Admin',
      active: true,
    },
    null,
    2
  );

  outputText.value = '';
  error.value = '';
  success.value = '';
};

const loadUnescapeExample = () => {
  const example = {
    name: 'JSON Toolkit',
    message: 'Hello "World"!',
    active: true,
  };

  inputText.value = JSON.stringify(JSON.stringify(example));
  outputText.value = '';
  error.value = '';
  success.value = '';
};

const clearAll = () => {
  inputText.value = '';
  outputText.value = '';
  error.value = '';
  success.value = '';
};

const copyResult = async () => {
  if (!outputText.value) return;

  try {
    await navigator.clipboard.writeText(outputText.value);
    success.value = 'Result copied to clipboard.';
  } catch {
    error.value = 'Failed to copy. Please copy manually.';
  }
};

const downloadResult = () => {
  if (!outputText.value) return;

  const blob = new Blob([outputText.value], {
    type: 'text/plain;charset=utf-8;',
  });

  const url = URL.createObjectURL(blob);
  const link = document.createElement('a');

  link.href = url;
  link.download = 'json-escaped.txt';
  link.click();

  setTimeout(() => URL.revokeObjectURL(url), 1000);
};
</script>

<template>
  <div class="tool-container">
    <div class="tool-header">
      <div>
        <h2>JSON Escape / Unescape</h2>
        <p>Escape JSON strings or restore escaped JSON data.</p>
      </div>

      <div class="header-actions">
        <button class="btn-secondary" @click="loadEscapeExample">
          Escape Example
        </button>
        <button class="btn-secondary" @click="loadUnescapeExample">
          Unescape Example
        </button>
        <button class="btn-secondary" @click="clearAll">
          Clear
        </button>
      </div>
    </div>

    <div class="editor-grid">
      <div class="editor-panel">
        <div class="panel-header">Input</div>
        <textarea
          v-model="inputText"
          placeholder="Paste your JSON or escaped JSON string here..."
          spellcheck="false"
        ></textarea>
      </div>

      <div class="editor-panel">
        <div class="panel-header">Output</div>
        <textarea
          v-model="outputText"
          placeholder="The result will appear here..."
          spellcheck="false"
          readonly
        ></textarea>
      </div>
    </div>

    <div class="action-bar">
      <div class="main-actions">
        <button class="btn-primary" @click="escapeJson">
          Escape JSON
        </button>
        <button class="btn-primary btn-unescape" @click="unescapeJson">
          Unescape JSON
        </button>
      </div>

      <div class="result-actions">
        <button
          class="btn-secondary"
          :disabled="!outputText"
          @click="copyResult"
        >
          Copy Result
        </button>
        <button
          class="btn-secondary"
          :disabled="!outputText"
          @click="downloadResult"
        >
          Download
        </button>
      </div>
    </div>

    <div v-if="error" class="message error-message">
      {{ error }}
    </div>

    <div v-if="success" class="message success-message">
      {{ success }}
    </div>

    <div class="privacy-note">
      🔒 All processing happens locally in your browser. Your data is never uploaded.
    </div>
  </div>
</template>

<style scoped>
.tool-container {
  padding: 24px;
  margin-bottom: 32px;
  background: #fff;
  border: 1px solid #e5e7eb;
  border-radius: 12px;
}

.tool-header,
.panel-header,
.action-bar,
.header-actions,
.result-actions,
.main-actions {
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
.result-actions,
.main-actions {
  gap: 8px;
}

.editor-grid {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 16px;
}

.editor-panel {
  min-width: 0;
  border: 1px solid #e2e8f0;
  border-radius: 8px;
  overflow: hidden;
}

.panel-header {
  padding: 12px 14px;
  background: #f8fafc;
  border-bottom: 1px solid #e2e8f0;
  font-size: 14px;
  font-weight: 600;
}

textarea {
  display: block;
  width: 100%;
  min-height: 320px;
  padding: 16px;
  border: none;
  outline: none;
  resize: vertical;
  font-family: "SFMono-Regular", Consolas, monospace;
  font-size: 13px;
  line-height: 1.6;
  color: #334155;
}

.action-bar {
  margin-top: 16px;
  gap: 12px;
}

button {
  padding: 9px 14px;
  border: 1px solid #dbe2ea;
  border-radius: 6px;
  background: #fff;
  color: #334155;
  font-size: 13px;
  font-weight: 500;
  cursor: pointer;
}

button:disabled {
  opacity: 0.45;
  cursor: not-allowed;
}

.btn-primary {
  color: #fff;
  background: #2563eb;
  border-color: #2563eb;
}

.btn-primary:hover {
  background: #1d4ed8;
}

.btn-unescape {
  background: #475569;
  border-color: #475569;
}

.btn-secondary:hover:not(:disabled) {
  background: #f8fafc;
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

  .header-actions {
    flex-wrap: wrap;
    justify-content: flex-start;
  }

  .editor-grid {
    grid-template-columns: 1fr;
  }

  .action-bar {
    align-items: flex-start;
    flex-direction: column;
  }

  .main-actions,
  .result-actions {
    flex-wrap: wrap;
  }
}
</style>
