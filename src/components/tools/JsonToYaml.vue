
<script setup lang="ts">
import { ref } from 'vue';
import { stringify, parse } from 'yaml';

const jsonText = ref('');
const yamlResult = ref('');
const error = ref('');
const success = ref('');

const loadExample = () => {
  jsonText.value = JSON.stringify(
    {
      name: 'JSON Toolkit',
      version: '1.0.0',
      active: true,
      settings: {
        theme: 'light',
        language: 'en',
      },
      features: ['Format', 'Validate', 'Minify', 'Convert'],
      users: [
        { id: 1, name: 'John' },
        { id: 2, name: 'Jane' },
      ],
    },
    null,
    2
  );

  yamlResult.value = '';
  error.value = '';
  success.value = '';
};

const convertToYaml = () => {
  error.value = '';
  success.value = '';
  yamlResult.value = '';

  if (!jsonText.value.trim()) {
    error.value = 'Please enter JSON data.';
    return;
  }

  try {
    const data = JSON.parse(jsonText.value);
    yamlResult.value = stringify(data);
    success.value = 'JSON successfully converted to YAML.';
  } catch (err) {
    error.value =
      err instanceof Error ? err.message : 'Invalid JSON data.';
  }
};

const copyYaml = async () => {
  if (!yamlResult.value) return;

  try {
    await navigator.clipboard.writeText(yamlResult.value);
    success.value = 'YAML copied to clipboard.';
  } catch {
    error.value = 'Failed to copy. Please copy the result manually.';
  }
};

const downloadYaml = () => {
  if (!yamlResult.value) return;

  const blob = new Blob([yamlResult.value], {
    type: 'text/yaml;charset=utf-8;',
  });

  const url = URL.createObjectURL(blob);
  const link = document.createElement('a');

  link.href = url;
  link.download = 'converted-data.yaml';
  link.click();

  setTimeout(() => URL.revokeObjectURL(url), 1000);
};

const clearAll = () => {
  jsonText.value = '';
  yamlResult.value = '';
  error.value = '';
  success.value = '';
};
</script>

<template>
  <div class="tool-container">
    <div class="tool-header">
      <div>
        <h2>JSON to YAML Converter</h2>
        <p>Convert JSON data into YAML format instantly.</p>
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

    <div class="editor-grid">
      <div class="editor-panel">
        <div class="panel-header">
          <span>JSON Input</span>
        </div>

        <textarea
          v-model="jsonText"
          placeholder="Paste your JSON data here..."
          spellcheck="false"
        ></textarea>
      </div>

      <div class="editor-panel">
        <div class="panel-header">
          <span>YAML Output</span>
          <span v-if="yamlResult" class="result-label">Converted</span>
        </div>

        <textarea
          v-model="yamlResult"
          placeholder="YAML output will appear here..."
          spellcheck="false"
          readonly
        ></textarea>
      </div>
    </div>

    <div class="action-bar">
      <button class="btn-primary" @click="convertToYaml">
        Convert to YAML
      </button>

      <div class="result-actions">
        <button
          class="btn-secondary"
          :disabled="!yamlResult"
          @click="copyYaml"
        >
          Copy YAML
        </button>

        <button
          class="btn-secondary"
          :disabled="!yamlResult"
          @click="downloadYaml"
        >
          Download YAML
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
      <span>🔒</span>
      All conversion happens locally in your browser. Your data is never uploaded.
    </div>
  </div>
</template>

<style scoped>
.tool-container {
  background: #fff;
  border: 1px solid #e5e7eb;
  border-radius: 12px;
  padding: 24px;
  margin-bottom: 32px;
}

.tool-header,
.panel-header,
.action-bar,
.header-actions,
.result-actions {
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
.result-actions {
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

.result-label {
  color: #16a34a;
  font-size: 12px;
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
  background: #fff;
}

.action-bar {
  margin-top: 16px;
  gap: 12px;
}

button {
  border: 1px solid #dbe2ea;
  border-radius: 6px;
  padding: 9px 14px;
  font-size: 13px;
  font-weight: 500;
  cursor: pointer;
  background: #fff;
  color: #334155;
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

  .editor-grid {
    grid-template-columns: 1fr;
  }

  .action-bar {
    align-items: flex-start;
    flex-direction: column;
  }

  .result-actions {
    width: 100%;
  }
}
</style>
