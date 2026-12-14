# 样式

```space-style
.stock-panel {
  display: flex;
  flex-direction: column;
  gap: 0.75rem;
  padding: 0.25rem 0;
}

.stock-header {
  display: flex;
  flex-wrap: wrap;
  align-items: center;
  gap: 0.5rem 0.75rem;
}

.stock-chip {
  padding: 0.05rem 0.45rem;
  border: 1px solid var(--ui-border-color, #d0d0d0);
  border-radius: 999px;
  font-size: 0.8em;
}

.stock-muted {
  opacity: 0.65;
  font-size: 0.9em;
}

.stock-total {
  margin-left: auto;
  font-variant-numeric: tabular-nums;
}

.stock-up { color: #d64545; }
.stock-down { color: #2f9e5f; }
.stock-flat { opacity: 0.75; }

html[data-sb-scheme="dark"] .stock-up { color: #f27272; }
html[data-sb-scheme="dark"] .stock-down { color: #4ec97a; }

.stock-overview {
  display: flex;
  flex-direction: column;
  gap: 0.4rem;
}

.stock-card-grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(7.5rem, 1fr));
  gap: 0.4rem;
}

.stock-card {
  border: 1px solid var(--ui-border-color, #e0e0e0);
  border-radius: 6px;
  padding: 0.4rem 0.5rem;
  font-variant-numeric: tabular-nums;
}

.stock-card-name {
  font-size: 0.8em;
  opacity: 0.75;
}

.stock-card-price {
  font-size: 1.1em;
  font-weight: 600;
}

.stock-card-pct {
  font-size: 0.85em;
}

.stock-overview-foot {
  display: flex;
  flex-wrap: wrap;
  gap: 0.75rem;
  font-size: 0.85em;
}

.stock-name-cell .stock-name {
  font-weight: 500;
}

.stock-code {
  font-size: 0.75em;
  opacity: 0.6;
  font-variant-numeric: tabular-nums;
}

.stock-pnl {
  font-variant-numeric: tabular-nums;
}

.stock-failures {
  display: flex;
  flex-direction: column;
  gap: 0.2rem;
  font-size: 0.85em;
}

.stock-failure {
  color: #d64545;
}

.stock-log {
  font-size: 0.8em;
}

.stock-log-line {
  font-family: var(--font-mono, monospace);
  white-space: pre-wrap;
}

.stock-log-ok { opacity: 0.7; }
.stock-log-fail { color: #d64545; }
```
