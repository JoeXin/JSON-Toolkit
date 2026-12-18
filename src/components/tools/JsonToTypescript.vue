
<script setup lang="ts">
import { ref } from 'vue';

const jsonText = ref('');
const interfaceName = ref('Root');
const tsResult = ref('');
const error = ref('');
const success = ref('');

const toPascalCase = (value: string) => {
  const result = value
    .replace(/[^a-zA-Z0-9]+/g, ' ')
    .trim()
    .split(/\s+/)
    .map((part) => part.charAt(0).toUpperCase() + part.slice(1))
    .join('');

  return /^[0-9]/.test(result) ? `Type${result}` : result || 'Root';
};

const inferType = (
  value: unknown,
  propertyName: string,
  interfaces: string[],
  depth = 0
): string => {
  if (value === null) return 'null';

  if (Array.isArray(value)) {
    if (value.length === 0) return 'unknown[]';

    const types = [
      ...new Set(
        value.map((item) =>
          inferType(item, propertyName, interfaces, depth + 1)
        )
      ),
    ];

    const itemType =
      types.length === 1 ? types[0] : `(${types.join(' | ')})`;

    return `${itemType}[]`;
  }

  if (typeof value === 'object') {
    const name = toPascalCase(propertyName);

    if (depth > 20) return 'Record<string, unknown>';

    const properties = Object.entries(
      value as Record<string, unknown>
    ).map(([key, item]) => {
      const optional = item === undefined ? '?' : '';
      const type = inferType(item, key, interfaces, depth + 1);
      const safeKey = /^[a-zA-Z_$][a-zA-Z0-9_$]*$/.test(key)
        ? key
        : JSON.stringify(key);

      return `  ${safeKey}${optional}: ${type};`;
    });

    interfaces.push(
      `export interface ${name} {\n${properties.join('\n')}\n}`
    );

    return name;
  }

  if (typeof value === 'string') return 'string';
  if (typeof value === 'number') return 'number';
  if (typeof value === 'boolean') return 'boolean';

  return 'unknown';
};

const convert = () => {
  error.value = '';
  success.value = '';
  tsResult.value = '';

  if (!jsonText.value.trim()) {
    error.value = 'Please enter JSON data.';
    return;
  }

  try {
    const data: unknown = JSON.parse(jsonText.value);

    if (
      data === null ||
      typeof data !== 'object' ||
      Array.isArray(data)
    ) {
      error.value = 'The root JSON value must be an object.';
      return;
    }

    const rootName = toPascalCase(interfaceName.value);
    const interfaces: string[] = [];

    const rootProperties = Object.entries(
      data as Record<string, unknown>
    ).map(([key, value]) => {
      const type = inferType(value, key, interfaces);
      const safeKey = /^[a-zA-Z_$][a-zA-Z0-9_$]*$/.test(key)
        ? key
        : JSON.stringify(key);

      return `  ${safeKey}: ${type};`;
    });

    const rootInterface =
      `export interface ${rootName} {\n` +
      `${rootProperties.join('\n')}\n}`;

    tsResult.value = [
      rootInterface,
      ...interfaces,
    ].join('\n\n');

    success.value = 'TypeScript interfaces generated successfully.';
  } catch (err) {
    error.value =
      err instanceof Error ? err.message : 'Invalid JSON data.';
  }
};

const loadExample = () => {
  interfaceName.value = 'User';

  jsonText.value = JSON.stringify(
    {
      id: 1,
      name: 'John',
      email: 'john@example.com',
      active: true,
      profile: {
        age: 25,
        city: 'New York',
      },
      roles: ['admin', 'editor'],
      projects: [
        {
          id: 101,
          title: 'Website',
        },
        {
          id: 102,
          title: 'Mobile App',
        },
      ],
    },
    null,
    2
  );

  tsResult.value = '';
  error.value = '';
  success.value = '';
};

const clearAll = () => {
  jsonText.value = '';
  tsResult.value = '';
  error.value = '';
  success.value = '';
};

const copyResult = async () => {
  if (!tsResult.value) return;

  try {
    await navigator.clipboard.writeText(tsResult.value);
    success.value = 'TypeScript code copied to clipboard.';
  } catch {
    error.value = 'Failed to copy. Please copy manually.';
  }
};

const downloadResult = () => {
  if (!tsResult.value) return;

  const blob = new Blob([tsResult.value], {
    type: 'text/plain;charset=utf-8;',
  });

  const url = URL.createObjectURL(blob);
  const link = document.createElement('a');

  link.href = url;
  link.download = 'generated-types.ts';
  link.click();

  setTimeout(() => URL.revokeObjectURL(url), 1000);
};
</script>

<template>
  <div class="tool-container">
    <div class="tool-header">
      <div>
        <h2>JSON to TypeScript Converter</h2>
        <p>Generate TypeScript interfaces from JSON data.</p>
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

    <div class="options-panel">
      <label for="interface-name">Root Interface Name</label>
      <input
        id="interface-name"
        v-model="interfaceName"
        type="text"
        placeholder="Root"
      />
    </div>

    <div class="editor-grid">
      <div class="editor-panel">
        <div class="panel-header">JSON Input</div>
        <textarea
          v-model="jsonText"
          placeholder="Paste your JSON object here..."
          spellcheck="false"
        ></textarea>
      </div>

      <div class="editor-panel">
        <div class="panel-header">TypeScript Output</div>
        <textarea
          v-model="tsResult"
          placeholder="Generated TypeScript interfaces will appear here..."
          spellcheck="false"
          readonly
        ></textarea>
      </div>
    </div>

    <div class="action-bar">
      <button class="btn-primary" @click="convert">
        Convert to TypeScript
      </button>

      <div class="result-actions">
        <button
          class="btn-secondary"
          :disabled="!tsResult"
          @click="copyResult"
        >
          Copy Code
        </button>

        <button
          class="btn-secondary"
          :disabled="!tsResult"
          @click="downloadResult"
        >
          Download .ts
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
      🔒 All conversion happens locally in your browser. Your data is never uploaded.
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

.options-panel {
  display: flex;
  align-items: center;
  gap: 12px;
  margin-bottom: 16px;
}

.options-panel label {
  color: #475569;
  font-size: 13px;
  font-weight: 600;
}

.options-panel input {
  width: 220px;
  padding: 9px 12px;
  border: 1px solid #dbe2ea;
  border-radius: 6px;
  outline: none;
  font-size: 13px;
}

.options-panel input:focus {
  border-color: #2563eb;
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

  .options-panel {
    align-items: flex-start;
    flex-direction: column;
  }

  .options-panel input {
    width: 100%;
  }
}
</style>
