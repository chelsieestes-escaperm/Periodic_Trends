<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<meta name="artifact-type" content="tool">
<meta name="design-style" content="nocturne">
<title>Dr. Mendeleev’s Locked Periodic Vault</title>
<link href="https://fonts.googleapis.com/css2?family=EB+Garamond:ital,wght@0,400..700;1,400..600&family=Plus+Jakarta+Sans:wght@400;500;600;700&family=JetBrains+Mono:wght@400;500;600&display=swap" rel="stylesheet">
<style>
:root {
  color-scheme: dark;

  /* 1. Nocturne style tokens */
  --background: #0a101d;
  --surface-container-low: #0e1626;
  --surface-container: #111b2e;
  --surface-container-high: #17243c;

  --on-surface: #f2ece1;
  --on-surface-variant: #9ba8bf;

  --outline: #384d73;
  --outline-variant: #21304d;

  --primary: #dfaa5b;
  --on-primary: #0a101d;
  --primary-container: #2b261c;
  --on-primary-container: #f5dcb0;
  --secondary: #687a99;
  --tertiary: #7cc4e8;
  --error: #f27474;
  --on-error: #1a0606;

  --data-1: #dfaa5b;
  --data-2: #7cc4e8;
  --data-3: #52d19c;
  --data-4: #e07a5f;
  --data-context: #4a5d80;

  --font-headline: 'EB Garamond', serif;
  --font-body: 'Plus Jakarta Sans', sans-serif;
  --font-label: 'JetBrains Mono', monospace;

  --rounded: 0.25rem;
  --rounded-lg: 0.375rem;
  --rounded-full: 9999px;

  --hairline: 1px solid var(--outline-variant);
  --hairline-strong: 1px solid var(--outline);
  --panel-highlight: inset 0 1px 0 rgba(242, 236, 225, 0.05);
  --brass-glow: radial-gradient(circle at 88% 12%, rgba(223, 170, 91, 0.08), transparent 45%);
  --heading-tracking: -0.015em;
  --label-tracking: 0.06em;
  --sky-tint: color-mix(in srgb, var(--tertiary) 12%, transparent);
  --brass-tint: color-mix(in srgb, var(--primary) 14%, transparent);

  /* 3. Shared tokens */
  --positive: #52d19c;
  --positive-tint: color-mix(in srgb, var(--positive) 14%, transparent);
  --error-tint: color-mix(in srgb, var(--error) 14%, transparent);
  --warning: #e07a5f;
  --warning-tint: color-mix(in srgb, var(--warning) 14%, transparent);
  --focus: var(--primary);

  /* Tool type scale */
  --display-size: clamp(1.85rem, 1.4rem + 1.4vw, 2.5rem);
  --headline-size: clamp(1.3rem, 1.1rem + 0.55vw, 1.6rem);
  --subhead-size: clamp(1.0625rem, 1rem + 0.25vw, 1.1875rem);
  --body-size: clamp(0.9375rem, 0.9rem + 0.15vw, 1rem);
  --label-size: 0.75rem;

  /* Spacing scale (4pt base) */
  --space-xs: 0.25rem;
  --space-sm: 0.5rem;
  --space-md: 1rem;
  --space-lg: 1.5rem;
  --space-xl: 2.5rem;
  --space-2xl: 4rem;
  --space-3xl: 6rem;

  /* Motion */
  --ease-out: cubic-bezier(0.16, 1, 0.3, 1);
  --ease-in-out: cubic-bezier(0.65, 0, 0.35, 1);
  --dur-micro: 120ms;
  --dur-short: 220ms;
  --dur-long: 420ms;
}

/* Base reset */
*, *::before, *::after { box-sizing: border-box; }
html, body {
  overflow-x: clip;
  margin: 0;
  padding: 0;
  background-color: var(--background);
  color: var(--on-surface);
  font-family: var(--font-body);
  font-size: var(--body-size);
  line-height: 1.55;
  -webkit-font-smoothing: antialiased;
}
header { position: static !important; }

button, input, select, textarea {
  font-family: inherit;
  color: inherit;
}

:focus-visible {
  outline: 2px solid var(--focus);
  outline-offset: 2px;
}

.page-shell {
  max-width: 1360px;
  margin: 0 auto;
  padding: var(--space-lg);
  display: grid;
  gap: var(--space-lg);
  overflow: hidden;
}
.page-shell * { min-width: 0; }

/* Hero header */
.hero-header {
  background-color: var(--background);
  background-image: var(--brass-glow);
  border-bottom: var(--hairline);
  padding-bottom: var(--space-lg);
  display: grid;
  gap: var(--space-md);
}

.hero-top-row {
  display: flex;
  flex-wrap: wrap;
  justify-content: space-between;
  align-items: flex-start;
  gap: var(--space-md);
}

.hero-title-group {
  max-width: 68ch;
}

.deck-brass {
  font-family: var(--font-label);
  font-size: var(--label-size);
  font-weight: 500;
  letter-spacing: var(--label-tracking);
  text-transform: uppercase;
  color: var(--primary);
  margin: 0 0 var(--space-xs) 0;
}

.page-title {
  font-family: var(--font-headline);
  font-size: var(--display-size);
  font-weight: 500;
  letter-spacing: var(--heading-tracking);
  line-height: 1.08;
  color: var(--on-surface);
  margin: 0;
}

.page-title em {
  font-style: italic;
  font-weight: 400;
  color: var(--primary);
}

.hero-lede {
  margin: var(--space-sm) 0 0 0;
  color: var(--on-surface-variant);
  max-width: 64ch;
}

/* Telemetry bar */
.telemetry-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(min(170px, 100%), 1fr));
  gap: var(--space-sm);
}

.telemetry-cell {
  background: var(--surface-container-low);
  border: var(--hairline);
  border-radius: var(--rounded);
  padding: var(--space-sm) var(--space-md);
  display: flex;
  flex-direction: column;
  gap: var(--space-xs);
}

.telemetry-label {
  font-family: var(--font-label);
  font-size: var(--label-size);
  font-weight: 500;
  letter-spacing: var(--label-tracking);
  text-transform: uppercase;
  color: var(--on-surface-variant);
}

.telemetry-value {
  font-family: var(--font-label);
  font-size: var(--subhead-size);
  font-weight: 600;
  font-variant-numeric: tabular-nums;
  color: var(--on-surface);
}

.telemetry-value.accent-brass { color: var(--primary); }
.telemetry-value.accent-sky { color: var(--tertiary); }
.telemetry-value.accent-mint { color: var(--positive); }

.telemetry-actions {
  display: flex;
  align-items: center;
  justify-content: flex-start;
  gap: var(--space-sm);
  flex-wrap: wrap;
}

/* Sequential Lock Stepper */
.lock-stepper {
  display: grid;
  grid-template-columns: repeat(6, minmax(0, 1fr));
  gap: var(--space-sm);
}

.lock-step-btn {
  background: var(--surface-container-low);
  border: var(--hairline);
  border-radius: var(--rounded-lg);
  padding: var(--space-sm) var(--space-md);
  text-align: left;
  cursor: pointer;
  min-height: 44px;
  display: flex;
  flex-direction: column;
  gap: var(--space-xs);
  transition: background-color var(--dur-short) var(--ease-out), border-color var(--dur-short) var(--ease-out), transform var(--dur-micro) var(--ease-out);
}

.lock-step-btn:hover:not(:disabled) {
  background: var(--surface-container-high);
  border-color: var(--outline);
}

.lock-step-btn.is-active {
  background: var(--surface-container);
  border-color: var(--primary);
  box-shadow: var(--panel-highlight);
}

.lock-step-btn.is-cracked {
  border-color: color-mix(in srgb, var(--positive) 45%, transparent);
  background: color-mix(in srgb, var(--positive) 6%, var(--surface-container-low));
}

.lock-step-btn:disabled {
  opacity: 0.52;
  cursor: not-allowed;
}

.step-head {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: var(--space-xs);
  width: 100%;
}

.step-num {
  font-family: var(--font-label);
  font-size: var(--label-size);
  font-weight: 600;
  letter-spacing: var(--label-tracking);
  text-transform: uppercase;
  color: var(--tertiary);
}

.lock-step-btn.is-active .step-num { color: var(--primary); }
.lock-step-btn.is-cracked .step-num { color: var(--positive); }

.step-status-icon {
  display: inline-flex;
  align-items: center;
  color: var(--on-surface-variant);
}
.lock-step-btn.is-active .step-status-icon { color: var(--primary); }
.lock-step-btn.is-cracked .step-status-icon { color: var(--positive); }

.step-name {
  font-size: 0.8125rem;
  font-weight: 600;
  color: var(--on-surface);
  white-space: nowrap;
  overflow: hidden;
  text-overflow: ellipsis;
}

.step-code-preview {
  font-family: var(--font-label);
  font-size: 0.7rem;
  color: var(--positive);
  letter-spacing: 0.04em;
}

/* Main Workspace Grid */
.vault-workspace {
  display: grid;
  grid-template-columns: minmax(0, 1.15fr) minmax(0, 1fr);
  gap: var(--space-lg);
  align-items: start;
}

/* Midnight Panels */
.panel {
  background: var(--surface-container);
  border: var(--hairline);
  box-shadow: var(--panel-highlight);
  border-radius: var(--rounded-lg);
  padding: var(--space-lg);
  display: grid;
  gap: var(--space-lg);
}

.coord-label {
  font-family: var(--font-label);
  font-size: var(--label-size);
  font-weight: 500;
  letter-spacing: var(--label-tracking);
  text-transform: uppercase;
  color: var(--tertiary);
  margin: 0;
}

.section-heading {
  font-family: var(--font-headline);
  font-size: var(--headline-size);
  font-weight: 500;
  letter-spacing: var(--heading-tracking);
  line-height: 1.12;
  color: var(--on-surface);
  margin: var(--space-xs) 0 0 0;
}

.goal-banner {
  background: var(--background);
  border: var(--hairline);
  border-left: 3px solid var(--primary);
  border-radius: var(--rounded);
  padding: var(--space-sm) var(--space-md);
  font-size: var(--body-size);
  color: var(--on-surface);
}

.goal-banner strong {
  color: var(--primary);
  font-weight: 600;
}

/* Clue Sections inside Lock */
.clue-stack {
  display: grid;
  gap: var(--space-lg);
}

.clue-card {
  border-top: var(--hairline);
  padding-top: var(--space-md);
  display: grid;
  gap: var(--space-md);
}

.clue-header {
  display: flex;
  flex-wrap: wrap;
  justify-content: space-between;
  align-items: baseline;
  gap: var(--space-sm);
}

.clue-title {
  font-family: var(--font-headline);
  font-size: var(--subhead-size);
  font-weight: 500;
  color: var(--on-surface);
  margin: 0;
}

.clue-copy {
  margin: 0;
  color: var(--on-surface-variant);
  max-width: 65ch;
}

.clue-copy strong {
  color: var(--on-surface);
  font-weight: 600;
}

/* Form controls */
.input-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(min(180px, 100%), 1fr));
  gap: var(--space-md);
  align-items: end;
}

.field-group {
  display: flex;
  flex-direction: column;
  gap: var(--space-xs);
}

.field-label {
  font-family: var(--font-label);
  font-size: var(--label-size);
  font-weight: 500;
  letter-spacing: var(--label-tracking);
  text-transform: uppercase;
  color: var(--on-surface-variant);
}

.field-hint-inline {
  font-family: var(--font-body);
  font-size: 0.8125rem;
  color: var(--on-surface-variant);
  text-transform: none;
  letter-spacing: normal;
  margin-top: 2px;
}

.vault-input,
.vault-select {
  background: var(--background);
  border: var(--hairline-strong);
  border-radius: var(--rounded);
  padding: 0.625rem var(--space-md);
  min-height: 44px;
  font-family: var(--font-label);
  font-size: var(--body-size);
  color: var(--on-surface);
  width: 100%;
  transition: border-color var(--dur-micro) var(--ease-out), box-shadow var(--dur-micro) var(--ease-out);
}

.vault-select {
  padding-right: 2.25rem;
  cursor: pointer;
}

.vault-input:hover,
.vault-select:hover {
  border-color: var(--tertiary);
}

.vault-input.is-error,
.vault-select.is-error {
  border-color: var(--error);
  box-shadow: 0 0 0 1px var(--error);
}

.vault-input.is-valid,
.vault-select.is-valid {
  border-color: var(--positive);
}

.inline-prose-blank {
  background: var(--surface-container-low);
  border: var(--hairline);
  border-radius: var(--rounded);
  padding: var(--space-md);
  line-height: 1.75;
  color: var(--on-surface);
}

.inline-blank-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(min(210px, 100%), 1fr));
  gap: var(--space-md);
  margin-top: var(--space-sm);
}

/* Segmented choice & sample sorting cards */
.sample-list {
  display: grid;
  gap: var(--space-sm);
}

.sample-row {
  background: var(--background);
  border: var(--hairline);
  border-radius: var(--rounded);
  padding: var(--space-md);
  display: grid;
  gap: var(--space-sm);
}

.sample-top {
  display: flex;
  flex-wrap: wrap;
  justify-content: space-between;
  align-items: center;
  gap: var(--space-sm);
}

.sample-name {
  font-weight: 600;
  color: var(--on-surface);
}

.sample-desc {
  margin: 0;
  font-size: 0.875rem;
  color: var(--on-surface-variant);
}

.choice-pill-group {
  display: flex;
  flex-wrap: wrap;
  gap: var(--space-sm);
}

.choice-btn {
  background: var(--surface-container-low);
  border: var(--hairline-strong);
  border-radius: var(--rounded);
  padding: var(--space-xs) var(--space-md);
  min-height: 44px;
  font-family: var(--font-label);
  font-size: 0.8125rem;
  font-weight: 500;
  color: var(--on-surface);
  cursor: pointer;
  transition: background-color var(--dur-micro) var(--ease-out), border-color var(--dur-micro) var(--ease-out), color var(--dur-micro) var(--ease-out);
}

.choice-btn:hover {
  background: var(--surface-container-high);
  border-color: var(--tertiary);
}

.choice-btn.is-selected {
  background: var(--brass-tint);
  border-color: var(--primary);
  color: var(--primary);
  font-weight: 600;
}

/* Sphere visualizer for Lock 4C & IE Chart for Lock 6B */
.visual-well {
  background: var(--background);
  border: var(--hairline);
  border-radius: var(--rounded);
  padding: var(--space-md);
  display: grid;
  gap: var(--space-sm);
}

.sphere-stage {
  display: flex;
  align-items: flex-end;
  justify-content: space-around;
  gap: var(--space-md);
  padding: var(--space-md) var(--space-sm);
  min-height: 150px;
}

.sphere-option {
  background: transparent;
  border: var(--hairline);
  border-radius: var(--rounded-lg);
  padding: var(--space-sm) var(--space-md);
  min-height: 44px;
  cursor: pointer;
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: var(--space-xs);
  transition: border-color var(--dur-micro) var(--ease-out), background-color var(--dur-micro) var(--ease-out);
}

.sphere-option:hover {
  border-color: var(--tertiary);
  background: var(--surface-container-low);
}

.sphere-option.is-selected {
  border-color: var(--primary);
  background: var(--brass-tint);
}

.sphere-label {
  font-family: var(--font-label);
  font-size: var(--label-size);
  color: var(--on-surface-variant);
}

/* Ordering widget for Lock 6A */
.order-stage {
  display: grid;
  gap: var(--space-sm);
}

.order-pool {
  display: flex;
  flex-wrap: wrap;
  gap: var(--space-sm);
}

.order-slots {
  display: grid;
  grid-template-columns: repeat(4, minmax(0, 1fr));
  gap: var(--space-sm);
}

.order-slot {
  background: var(--surface-container-low);
  border: var(--hairline);
  border-radius: var(--rounded);
  padding: var(--space-sm);
  text-align: center;
  display: flex;
  flex-direction: column;
  gap: 2px;
}

.order-slot-caption {
  font-family: var(--font-label);
  font-size: 0.6875rem;
  color: var(--on-surface-variant);
  text-transform: uppercase;
}

.order-slot-val {
  font-family: var(--font-label);
  font-size: var(--subhead-size);
  font-weight: 600;
  color: var(--primary);
}

/* Observation Well: Assembled Master Code */
.observation-well {
  background: var(--background);
  border: var(--hairline);
  border-radius: var(--rounded);
  padding: var(--space-md);
  display: flex;
  flex-wrap: wrap;
  justify-content: space-between;
  align-items: center;
  gap: var(--space-md);
}

.assembled-code-display {
  font-family: var(--font-label);
  font-size: clamp(1.125rem, 1rem + 0.5vw, 1.375rem);
  font-weight: 600;
  letter-spacing: 0.08em;
  color: var(--primary);
  font-variant-numeric: tabular-nums;
}

/* Buttons */
.btn-row {
  display: flex;
  flex-wrap: wrap;
  gap: var(--space-sm);
  align-items: end;
}

.btn {
  border-radius: var(--rounded);
  padding: 0.625rem var(--space-lg);
  min-height: 44px;
  font-family: var(--font-label);
  font-size: 0.8125rem;
  font-weight: 500;
  letter-spacing: 0.04em;
  text-transform: uppercase;
  cursor: pointer;
  display: inline-flex;
  align-items: center;
  justify-content: center;
  gap: var(--space-sm);
  border: 1px solid transparent;
  transition: background-color var(--dur-micro) var(--ease-out), border-color var(--dur-micro) var(--ease-out), transform var(--dur-micro) var(--ease-out);
}

.btn:active:not(:disabled) {
  transform: translateY(1px);
}

.btn:disabled {
  opacity: 0.5;
  cursor: not-allowed;
}

.btn-primary {
  background: var(--primary);
  color: var(--on-primary);
  font-weight: 600;
}

.btn-primary:hover:not(:disabled) {
  background: var(--on-primary-container);
}

.btn-secondary {
  background: transparent;
  border: var(--hairline-strong);
  color: var(--on-surface);
}

.btn-secondary:hover:not(:disabled) {
  background: var(--surface-container-high);
  border-color: var(--tertiary);
}

.btn-sm {
  padding: var(--space-xs) var(--space-md);
  font-size: var(--label-size);
}

.btn-danger-armed {
  background: var(--error-tint);
  border-color: var(--error);
  color: var(--error);
}

/* Diagnostic & Hint Banners */
.feedback-banner {
  border-radius: var(--rounded);
  padding: var(--space-md);
  border: var(--hairline);
  display: grid;
  gap: var(--space-xs);
  animation: fadeSlide var(--dur-short) var(--ease-out);
}

.feedback-banner.is-error {
  background: var(--error-tint);
  border-color: var(--error);
  color: var(--on-surface);
}

.feedback-banner.is-success {
  background: var(--positive-tint);
  border-color: var(--positive);
  color: var(--on-surface);
}

.feedback-banner.is-hint {
  background: var(--sky-tint);
  border-color: color-mix(in srgb, var(--tertiary) 45%, transparent);
  color: var(--on-surface);
}

.feedback-title {
  font-family: var(--font-label);
  font-size: var(--label-size);
  font-weight: 600;
  letter-spacing: var(--label-tracking);
  text-transform: uppercase;
}

.feedback-banner.is-error .feedback-title { color: var(--error); }
.feedback-banner.is-success .feedback-title { color: var(--positive); }
.feedback-banner.is-hint .feedback-title { color: var(--tertiary); }

/* Right Column: Reference Instrument */
.instrument-column {
  display: grid;
  gap: var(--space-lg);
}

.instrument-switcher {
  display: flex;
  flex-wrap: wrap;
  gap: var(--space-sm);
}

.mode-chip {
  background: var(--background);
  border: var(--hairline-strong);
  border-radius: var(--rounded);
  padding: var(--space-xs) var(--space-md);
  min-height: 44px;
  font-family: var(--font-label);
  font-size: var(--label-size);
  text-transform: uppercase;
  letter-spacing: var(--label-tracking);
  color: var(--on-surface-variant);
  cursor: pointer;
  transition: border-color var(--dur-micro) var(--ease-out), color var(--dur-micro) var(--ease-out), background-color var(--dur-micro) var(--ease-out);
}

.mode-chip:hover {
  border-color: var(--tertiary);
  color: var(--on-surface);
}

.mode-chip.is-active {
  background: var(--sky-tint);
  border-color: var(--tertiary);
  color: var(--tertiary);
  font-weight: 600;
}

/* Interactive Periodic Table */
.ptable-scroll-wrap {
  overflow-x: auto;
  padding-bottom: var(--space-xs);
}

.ptable-grid {
  display: grid;
  grid-template-columns: repeat(18, minmax(26px, 1fr));
  gap: 2px;
  min-width: 520px;
}

.pt-cell {
  background: var(--surface-container-low);
  border: 1px solid var(--outline-variant);
  border-radius: 3px;
  padding: 3px 2px;
  min-height: 36px;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  cursor: pointer;
  text-align: center;
  transition: transform var(--dur-micro) var(--ease-out), border-color var(--dur-micro) var(--ease-out), background-color var(--dur-micro) var(--ease-out);
}

.pt-cell:hover {
  border-color: var(--primary);
  background: var(--surface-container-high);
  transform: translateY(-1px);
  z-index: 2;
}

.pt-cell.is-selected {
  border-color: var(--primary);
  background: var(--brass-tint);
  box-shadow: 0 0 0 1px var(--primary);
}

.pt-cell.is-placeholder {
  cursor: default;
  background: var(--background);
  border-style: dashed;
  opacity: 0.75;
}
.pt-cell.is-placeholder:hover {
  transform: none;
  border-color: var(--outline-variant);
}

/* Color-coding modes */
.ptable-grid[data-mode="class"] .pt-cell[data-class="M"] {
  background: color-mix(in srgb, var(--tertiary) 13%, var(--surface-container-low));
  border-color: color-mix(in srgb, var(--tertiary) 35%, var(--outline-variant));
}
.ptable-grid[data-mode="class"] .pt-cell[data-class="S"] {
  background: color-mix(in srgb, var(--primary) 18%, var(--surface-container-low));
  border-color: color-mix(in srgb, var(--primary) 50%, var(--outline-variant));
}
.ptable-grid[data-mode="class"] .pt-cell[data-class="N"] {
  background: color-mix(in srgb, var(--positive) 14%, var(--surface-container-low));
  border-color: color-mix(in srgb, var(--positive) 38%, var(--outline-variant));
}

.ptable-grid[data-mode="block"] .pt-cell[data-block="s"] {
  background: color-mix(in srgb, var(--primary) 18%, var(--surface-container-low));
  border-color: color-mix(in srgb, var(--primary) 45%, var(--outline-variant));
}
.ptable-grid[data-mode="block"] .pt-cell[data-block="p"] {
  background: color-mix(in srgb, var(--positive) 14%, var(--surface-container-low));
  border-color: color-mix(in srgb, var(--positive) 40%, var(--outline-variant));
}
.ptable-grid[data-mode="block"] .pt-cell[data-block="d"] {
  background: color-mix(in srgb, var(--tertiary) 14%, var(--surface-container-low));
  border-color: color-mix(in srgb, var(--tertiary) 40%, var(--outline-variant));
}
.ptable-grid[data-mode="block"] .pt-cell[data-block="f"] {
  background: color-mix(in srgb, var(--warning) 16%, var(--surface-container-low));
  border-color: color-mix(in srgb, var(--warning) 45%, var(--outline-variant));
}

.pt-num {
  font-family: var(--font-label);
  font-size: 0.5625rem;
  line-height: 1;
  color: var(--on-surface-variant);
}

.pt-sym {
  font-family: var(--font-label);
  font-size: 0.72rem;
  font-weight: 600;
  line-height: 1.15;
  color: var(--on-surface);
}

.pt-gap-row {
  grid-column: 1 / -1;
  height: 8px;
}

.pt-legend {
  display: flex;
  flex-wrap: wrap;
  gap: var(--space-md);
  font-family: var(--font-label);
  font-size: var(--label-size);
  color: var(--on-surface-variant);
}

.legend-item {
  display: inline-flex;
  align-items: center;
  gap: var(--space-xs);
}

.legend-swatch {
  width: 12px;
  height: 12px;
  border-radius: 2px;
  border: 1px solid var(--outline);
}
.swatch-metal { background: color-mix(in srgb, var(--tertiary) 35%, transparent); }
.swatch-metalloid { background: color-mix(in srgb, var(--primary) 45%, transparent); }
.swatch-nonmetal { background: color-mix(in srgb, var(--positive) 35%, transparent); }
.swatch-fblock { background: color-mix(in srgb, var(--warning) 40%, transparent); }

/* Element Inspector */
.element-inspector {
  background: var(--background);
  border: var(--hairline);
  border-radius: var(--rounded);
  padding: var(--space-md);
  display: grid;
  gap: var(--space-sm);
}

.inspector-header {
  display: flex;
  justify-content: space-between;
  align-items: baseline;
  gap: var(--space-sm);
  border-bottom: var(--hairline);
  padding-bottom: var(--space-xs);
}

.inspector-name {
  font-family: var(--font-headline);
  font-size: var(--headline-size);
  font-weight: 500;
  color: var(--on-surface);
  margin: 0;
}

.inspector-stats {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(min(115px, 100%), 1fr));
  gap: var(--space-sm);
}

.stat-pair {
  display: flex;
  flex-direction: column;
  gap: 2px;
}

.stat-k {
  font-family: var(--font-label);
  font-size: 0.6875rem;
  text-transform: uppercase;
  letter-spacing: var(--label-tracking);
  color: var(--on-surface-variant);
}

.stat-v {
  font-family: var(--font-label);
  font-size: 0.875rem;
  font-weight: 600;
  font-variant-numeric: tabular-nums;
  color: var(--on-surface);
}

/* Quantitative Data Station Table */
.data-table {
  width: 100%;
  border-collapse: collapse;
  font-size: 0.875rem;
}

.data-table th {
  font-family: var(--font-label);
  font-size: var(--label-size);
  font-weight: 500;
  text-transform: uppercase;
  letter-spacing: var(--label-tracking);
  color: var(--tertiary);
  text-align: left;
  padding: var(--space-sm) var(--space-xs);
  border-bottom: var(--hairline-strong);
}

.data-table th.num,
.data-table td.num {
  text-align: right;
  font-family: var(--font-label);
  font-variant-numeric: tabular-nums;
}

.data-table td {
  padding: var(--space-sm) var(--space-xs);
  border-bottom: var(--hairline);
  color: var(--on-surface);
}

.data-table td.diff-col {
  color: var(--primary);
  font-weight: 600;
}

/* Cracked Codes Logbook */
.logbook-list {
  display: grid;
  gap: var(--space-xs);
}

.logbook-row {
  display: flex;
  justify-content: space-between;
  align-items: center;
  gap: var(--space-sm);
  padding: var(--space-xs) var(--space-sm);
  background: var(--background);
  border: var(--hairline);
  border-radius: var(--rounded);
  font-family: var(--font-label);
  font-size: 0.8125rem;
}

.logbook-code {
  color: var(--positive);
  font-weight: 600;
}

.logbook-sealed {
  color: var(--on-surface-variant);
}

/* Victory Panel */
.victory-panel {
  border-color: var(--positive);
  background: linear-gradient(180deg, color-mix(in srgb, var(--positive) 8%, var(--surface-container)) 0%, var(--surface-container) 100%);
}

.badge {
  background: var(--sky-tint);
  color: var(--tertiary);
  border: 1px solid color-mix(in srgb, var(--tertiary) 35%, transparent);
  border-radius: var(--rounded);
  padding: var(--space-xs) var(--space-sm);
  font-family: var(--font-label);
  font-size: var(--label-size);
  display: inline-flex;
  align-items: center;
  gap: var(--space-xs);
}

.badge-brass {
  background: var(--brass-tint);
  color: var(--primary);
  border-color: color-mix(in srgb, var(--primary) 35%, transparent);
}

.badge-mint {
  background: var(--positive-tint);
  color: var(--positive);
  border-color: color-mix(in srgb, var(--positive) 40%, transparent);
}

.trends-strip {
  background: var(--background);
  border: var(--hairline);
  border-radius: var(--rounded);
  padding: var(--space-sm) var(--space-md);
  display: grid;
  gap: var(--space-xs);
  font-size: 0.8125rem;
  color: var(--on-surface-variant);
}

.trends-strip strong { color: var(--primary); }

@keyframes fadeSlide {
  from { opacity: 0; transform: translateY(6px); }
  to { opacity: 1; transform: translateY(0); }
}

@media (max-width: 1024px) {
  .vault-workspace {
    grid-template-columns: 1fr;
  }
  .lock-stepper {
    grid-template-columns: repeat(3, minmax(0, 1fr));
  }
}

@media (max-width: 640px) {
  .page-shell {
    padding: var(--space-sm);
    gap: var(--space-md);
  }
  .panel {
    padding: var(--space-md);
  }
  .lock-stepper {
    grid-template-columns: repeat(2, minmax(0, 1fr));
  }
  .order-slots {
    grid-template-columns: repeat(2, minmax(0, 1fr));
  }
}

@media (prefers-reduced-motion: reduce) {
  *, *::before, *::after {
    animation-duration: 0.01ms !important;
    transition-duration: 0.01ms !important;
    scroll-behavior: auto !important;
  }
}
</style>
</head>
<body>
<div class="page-shell">
  <header class="hero-header">
    <div class="hero-top-row">
      <div class="hero-title-group">
        <p class="deck-brass">Dr. Mendeleev’s Laboratory · Digital Vault Override Protocol</p>
        <h1 class="page-title">Dr. Mendeleev’s <em>Locked</em> Periodic Vault</h1>
        <p class="hero-lede">
          Dr. Dmitri Mendeleev’s modernized digital vault has locked down due to a containment breach. Crack all 6 sequential digital locks using your periodic table instrument and mastery of atomic structure and periodic trends to unseal the exit door.
        </p>
      </div>
      <div class="telemetry-actions">
        <button type="button" class="btn btn-secondary btn-sm" id="reset-vault-btn" onclick="handleResetVault(this)">
          Reset Vault
        </button>
      </div>
    </div>

    <div class="telemetry-grid" aria-label="Vault telemetry">
      <div class="telemetry-cell">
        <span class="telemetry-label">Containment Status</span>
        <span class="telemetry-value accent-brass" id="status-readout">LOCKDOWN ACTIVE</span>
      </div>
      <div class="telemetry-cell">
        <span class="telemetry-label">Locks Cracked</span>
        <span class="telemetry-value accent-mint" id="progress-readout">0 / 6</span>
      </div>
      <div class="telemetry-cell">
        <span class="telemetry-label">Active Stage</span>
        <span class="telemetry-value accent-sky" id="stage-readout">Lock 1 · Founders’ Archives</span>
      </div>
      <div class="telemetry-cell">
        <span class="telemetry-label">Elapsed / Attempts</span>
        <span class="telemetry-value" id="timer-readout">00:00 · 0 tries</span>
      </div>
    </div>
  </header>

  <nav class="lock-stepper" id="lock-stepper" aria-label="Sequential Vault Locks">
    <!-- Rendered dynamically -->
  </nav>

  <main class="vault-workspace">
    <!-- Left Column: Active Lock Terminal -->
    <section aria-label="Active Lock Terminal" id="lock-terminal-mount">
      <!-- Rendered dynamically -->
    </section>

    <!-- Right Column: Mendeleev Reference Instrument -->
    <aside class="instrument-column" aria-label="Mendeleev Reference Instrument">
      <div class="panel">
        <div>
          <p class="coord-label">Reference Instrument · 118 Elements</p>
          <h2 class="section-heading">Periodic Table &amp; Data Station</h2>
        </div>

        <div class="instrument-switcher" role="group" aria-label="Periodic table view modes">
          <button type="button" class="mode-chip is-active" id="mode-standard" onclick="setTableMode('standard')">Standard</button>
          <button type="button" class="mode-chip" id="mode-class" onclick="setTableMode('class')">Metal / Nonmetal</button>
          <button type="button" class="mode-chip" id="mode-block" onclick="setTableMode('block')">s / p / d / f Blocks</button>
          <button type="button" class="mode-chip" id="mode-trends" onclick="setTableMode('trends')">Periodic Trends</button>
        </div>

        <div id="trends-overlay-note" class="trends-strip" hidden>
          <div><strong>Atomic Radius:</strong> Decreases left → right across a period (higher effective nuclear charge); increases top → bottom down a group (more energy levels).</div>
          <div><strong>Ionization Energy &amp; Electronegativity:</strong> Increase left → right across a period; decrease top → bottom down a group.</div>
        </div>

        <div id="pt-legend-area" class="pt-legend" hidden></div>

        <div class="ptable-scroll-wrap">
          <div class="ptable-grid" id="ptable-grid" data-mode="standard" role="grid" aria-label="Interactive Periodic Table">
            <!-- Populated by JS -->
          </div>
        </div>

        <div class="element-inspector" id="element-inspector" aria-live="polite">
          <!-- Populated on element click -->
        </div>
      </div>

      <!-- Teacher Reference: Quantitative Data Station -->
      <div class="panel">
        <div>
          <p class="coord-label">Data Station · Quantitative Reference</p>
          <h2 class="section-heading">Oxygen (O) vs. Beryllium (Be)</h2>
          <p class="clue-copy">Reference empirical values for Period 2 difference calculations (use classroom reference chart values if slightly different).</p>
        </div>
        <div class="ptable-scroll-wrap">
          <table class="data-table">
            <thead>
              <tr>
                <th>Property</th>
                <th class="num">Oxygen (O)</th>
                <th class="num">Beryllium (Be)</th>
                <th class="num">|O − Be|</th>
              </tr>
            </thead>
            <tbody>
              <tr>
                <td>Atomic Radius</td>
                <td class="num">~60 pm <span class="stat-k">(48 cov.)</span></td>
                <td class="num">~112 pm <span class="stat-k">(105 cov.)</span></td>
                <td class="num diff-col">52 pm (or 57 pm)</td>
              </tr>
              <tr>
                <td>Ionic Radius</td>
                <td class="num">140 pm (O²⁻)</td>
                <td class="num">45 pm (Be²⁺)</td>
                <td class="num diff-col">95 pm</td>
              </tr>
              <tr>
                <td>1st Ionization Energy</td>
                <td class="num">1,314 kJ/mol</td>
                <td class="num">900 kJ/mol</td>
                <td class="num diff-col">414 kJ/mol</td>
              </tr>
              <tr>
                <td>Electronegativity (Pauling)</td>
                <td class="num">3.44</td>
                <td class="num">1.57</td>
                <td class="num diff-col">1.87</td>
              </tr>
            </tbody>
          </table>
        </div>
      </div>

      <!-- Cracked Codes Logbook -->
      <div class="panel">
        <div>
          <p class="coord-label">Archival Logbook</p>
          <h2 class="section-heading">Vault Override Codes</h2>
        </div>
        <div class="logbook-list" id="logbook-list">
          <!-- Rendered dynamically -->
        </div>
      </div>
    </aside>
  </main>
</div>

<api-shim></api-shim>
<script>
// Complete 118-element dataset [Z, Symbol, Name, Mass, Period, Group(1-18 or 0 for f-block), Block, Class(M/S/N), GridRow, GridCol]
const ELEMENTS = [
  [1,`H`,`Hydrogen`,1.008,1,1,`s`,`N`,1,1],
  [2,`He`,`Helium`,4.003,1,18,`s`,`N`,1,18],
  [3,`Li`,`Lithium`,6.94,2,1,`s`,`M`,2,1],
  [4,`Be`,`Beryllium`,9.012,2,2,`s`,`M`,2,2],
  [5,`B`,`Boron`,10.81,2,13,`p`,`S`,2,13],
  [6,`C`,`Carbon`,12.011,2,14,`p`,`N`,2,14],
  [7,`N`,`Nitrogen`,14.007,2,15,`p`,`N`,2,15],
  [8,`O`,`Oxygen`,15.999,2,16,`p`,`N`,2,16],
  [9,`F`,`Fluorine`,18.998,2,17,`p`,`N`,2,17],
  [10,`Ne`,`Neon`,20.180,2,18,`p`,`N`,2,18],
  [11,`Na`,`Sodium`,22.990,3,1,`s`,`M`,3,1],
  [12,`Mg`,`Magnesium`,24.305,3,2,`s`,`M`,3,2],
  [13,`Al`,`Aluminum`,26.982,3,13,`p`,`M`,3,13],
  [14,`Si`,`Silicon`,28.085,3,14,`p`,`S`,3,14],
  [15,`P`,`Phosphorus`,30.974,3,15,`p`,`N`,3,15],
  [16,`S`,`Sulfur`,32.06,3,16,`p`,`N`,3,16],
  [17,`Cl`,`Chlorine`,35.45,3,17,`p`,`N`,3,17],
  [18,`Ar`,`Argon`,39.948,3,18,`p`,`N`,3,18],
  [19,`K`,`Potassium`,39.098,4,1,`s`,`M`,4,1],
  [20,`Ca`,`Calcium`,40.078,4,2,`s`,`M`,4,2],
  [21,`Sc`,`Scandium`,44.956,4,3,`d`,`M`,4,3],
  [22,`Ti`,`Titanium`,47.867,4,4,`d`,`M`,4,4],
  [23,`V`,`Vanadium`,50.942,4,5,`d`,`M`,4,5],
  [24,`Cr`,`Chromium`,51.996,4,6,`d`,`M`,4,6],
  [25,`Mn`,`Manganese`,54.938,4,7,`d`,`M`,4,7],
  [26,`Fe`,`Iron`,55.845,4,8,`d`,`M`,4,8],
  [27,`Co`,`Cobalt`,58.933,4,9,`d`,`M`,4,9],
  [28,`Ni`,`Nickel`,58.693,4,10,`d`,`M`,4,10],
  [29,`Cu`,`Copper`,63.546,4,11,`d`,`M`,4,11],
  [30,`Zn`,`Zinc`,65.38,4,12,`d`,`M`,4,12],
  [31,`Ga`,`Gallium`,69.723,4,13,`p`,`M`,4,13],
  [32,`Ge`,`Germanium`,72.630,4,14,`p`,`S`,4,14],
  [33,`As`,`Arsenic`,74.922,4,15,`p`,`S`,4,15],
  [34,`Se`,`Selenium`,78.971,4,16,`p`,`N`,4,16],
  [35,`Br`,`Bromine`,79.904,4,17,`p`,`N`,4,17],
  [36,`Kr`,`Krypton`,83.798,4,18,`p`,`N`,4,18],
  [37,`Rb`,`Rubidium`,85.468,5,1,`s`,`M`,5,1],
  [38,`Sr`,`Strontium`,87.62,5,2,`s`,`M`,5,2],
  [39,`Y`,`Yttrium`,88.906,5,3,`d`,`M`,5,3],
  [40,`Zr`,`Zirconium`,91.224,5,4,`d`,`M`,5,4],
  [41,`Nb`,`Niobium`,92.906,5,5,`d`,`M`,5,5],
  [42,`Mo`,`Molybdenum`,95.95,5,6,`d`,`M`,5,6],
  [43,`Tc`,`Technetium`,98.0,5,7,`d`,`M`,5,7],
  [44,`Ru`,`Ruthenium`,101.07,5,8,`d`,`M`,5,8],
  [45,`Rh`,`Rhodium`,102.91,5,9,`d`,`M`,5,9],
  [46,`Pd`,`Palladium`,106.42,5,10,`d`,`M`,5,10],
  [47,`Ag`,`Silver`,107.87,5,11,`d`,`M`,5,11],
  [48,`Cd`,`Cadmium`,112.41,5,12,`d`,`M`,5,12],
  [49,`In`,`Indium`,114.82,5,13,`p`,`M`,5,13],
  [50,`Sn`,`Tin`,118.71,5,14,`p`,`M`,5,14],
  [51,`Sb`,`Antimony`,121.76,5,15,`p`,`S`,5,15],
  [52,`Te`,`Tellurium`,127.60,5,16,`p`,`S`,5,16],
  [53,`I`,`Iodine`,126.90,5,17,`p`,`N`,5,17],
  [54,`Xe`,`Xenon`,131.29,5,18,`p`,`N`,5,18],
  [55,`Cs`,`Cesium`,132.91,6,1,`s`,`M`,6,1],
  [56,`Ba`,`Barium`,137.33,6,2,`s`,`M`,6,2],
  [57,`La`,`Lanthanum`,138.91,6,3,`f`,`M`,9,4],
  [58,`Ce`,`Cerium`,140.12,6,0,`f`,`M`,9,5],
  [59,`Pr`,`Praseodymium`,140.91,6,0,`f`,`M`,9,6],
  [60,`Nd`,`Neodymium`,144.24,6,0,`f`,`M`,9,7],
  [61,`Pm`,`Promethium`,145.0,6,0,`f`,`M`,9,8],
  [62,`Sm`,`Samarium`,150.36,6,0,`f`,`M`,9,9],
  [63,`Eu`,`Europium`,151.96,6,0,`f`,`M`,9,10],
  [64,`Gd`,`Gadolinium`,157.25,6,0,`f`,`M`,9,11],
  [65,`Tb`,`Terbium`,158.93,6,0,`f`,`M`,9,12],
  [66,`Dy`,`Dysprosium`,162.50,6,0,`f`,`M`,9,13],
  [67,`Ho`,`Holmium`,164.93,6,0,`f`,`M`,9,14],
  [68,`Er`,`Erbium`,167.26,6,0,`f`,`M`,9,15],
  [69,`Tm`,`Thulium`,168.93,6,0,`f`,`M`,9,16],
  [70,`Yb`,`Ytterbium`,173.05,6,0,`f`,`M`,9,17],
  [71,`Lu`,`Lutetium`,174.97,6,0,`f`,`M`,9,18],
  [72,`Hf`,`Hafnium`,178.49,6,4,`d`,`M`,6,4],
  [73,`Ta`,`Tantalum`,180.95,6,5,`d`,`M`,6,5],
  [74,`W`,`Tungsten`,183.84,6,6,`d`,`M`,6,6],
  [75,`Re`,`Rhenium`,186.21,6,7,`d`,`M`,6,7],
  [76,`Os`,`Osmium`,190.23,6,8,`d`,`M`,6,8],
  [77,`Ir`,`Iridium`,192.22,6,9,`d`,`M`,6,9],
  [78,`Pt`,`Platinum`,195.08,6,10,`d`,`M`,6,10],
  [79,`Au`,`Gold`,196.97,6,11,`d`,`M`,6,11],
  [80,`Hg`,`Mercury`,200.59,6,12,`d`,`M`,6,12],
  [81,`Tl`,`Thallium`,204.38,6,13,`p`,`M`,6,13],
  [82,`Pb`,`Lead`,207.2,6,14,`p`,`M`,6,14],
  [83,`Bi`,`Bismuth`,208.98,6,15,`p`,`M`,6,15],
  [84,`Po`,`Polonium`,209.0,6,16,`p`,`S`,6,16],
  [85,`At`,`Astatine`,210.0,6,17,`p`,`S`,6,17],
  [86,`Rn`,`Radon`,222.0,6,18,`p`,`N`,6,18],
  [87,`Fr`,`Francium`,223.0,7,1,`s`,`M`,7,1],
  [88,`Ra`,`Radium`,226.0,7,2,`s`,`M`,7,2],
  [89,`Ac`,`Actinium`,227.0,7,3,`f`,`M`,10,4],
  [90,`Th`,`Thorium`,232.04,7,0,`f`,`M`,10,5],
  [91,`Pa`,`Protactinium`,231.04,7,0,`f`,`M`,10,6],
  [92,`U`,`Uranium`,238.03,7,0,`f`,`M`,10,7],
  [93,`Np`,`Neptunium`,237.0,7,0,`f`,`M`,10,8],
  [94,`Pu`,`Plutonium`,244.0,7,0,`f`,`M`,10,9],
  [95,`Am`,`Americium`,243.0,7,0,`f`,`M`,10,10],
  [96,`Cm`,`Curium`,247.0,7,0,`f`,`M`,10,11],
  [97,`Bk`,`Berkelium`,247.0,7,0,`f`,`M`,10,12],
  [98,`Cf`,`Californium`,251.0,7,0,`f`,`M`,10,13],
  [99,`Es`,`Einsteinium`,252.0,7,0,`f`,`M`,10,14],
  [100,`Fm`,`Fermium`,257.0,7,0,`f`,`M`,10,15],
  [101,`Md`,`Mendelevium`,258.0,7,0,`f`,`M`,10,16],
  [102,`No`,`Nobelium`,259.0,7,0,`f`,`M`,10,17],
  [103,`Lr`,`Lawrencium`,266.0,7,0,`f`,`M`,10,18],
  [104,`Rf`,`Rutherfordium`,267.0,7,4,`d`,`M`,7,4],
  [105,`Db`,`Dubnium`,268.0,7,5,`d`,`M`,7,5],
  [106,`Sg`,`Seaborgium`,269.0,7,6,`d`,`M`,7,6],
  [107,`Bh`,`Bohrium`,270.0,7,7,`d`,`M`,7,7],
  [108,`Hs`,`Hassium`,277.0,7,8,`d`,`M`,7,8],
  [109,`Mt`,`Meitnerium`,278.0,7,9,`d`,`M`,7,9],
  [110,`Ds`,`Darmstadtium`,281.0,7,10,`d`,`M`,7,10],
  [111,`Rg`,`Roentgenium`,282.0,7,11,`d`,`M`,7,11],
  [112,`Cn`,`Copernicium`,285.0,7,12,`d`,`M`,7,12],
  [113,`Nh`,`Nihonium`,286.0,7,13,`p`,`M`,7,13],
  [114,`Fl`,`Flerovium`,289.0,7,14,`p`,`M`,7,14],
  [115,`Mc`,`Moscovium`,290.0,7,15,`p`,`M`,7,15],
  [116,`Lv`,`Livermorium`,293.0,7,16,`p`,`M`,7,16],
  [117,`Ts`,`Tennessine`,294.0,7,17,`p`,`S`,7,17],
  [118,`Og`,`Oganesson`,294.0,7,18,`p`,`N`,7,18]
];

const LOCK_META = [
  { id: 1, title: `Founders’ Archives`, topic: `History & Map Layout`, codeDisplay: `2 - 6 - 4 - 1` },
  { id: 2, title: `Material Sorting Chamber`, topic: `Metals, Nonmetals & Metalloids`, codeDisplay: `N - S - M - N · Ge` },
  { id: 3, title: `Family Cipher`, topic: `Groups & Electron Configurations`, codeDisplay: `7 - 2 - d - f · Mg-I-Ar-Sc` },
  { id: 4, title: `Atomic Shrink-Ray`, topic: `Atomic Radius Trends`, codeDisplay: `N - B - K - S` },
  { id: 5, title: `Ionization Vault`, topic: `Ionic Radius & Octet Rule`, codeDisplay: `+1 / -2 / +3 / -1` },
  { id: 6, title: `Final Override`, topic: `IE, Electronegativity & E119`, codeDisplay: `F-N-C-C | 2 | 1` }
];

function createDefaultState() {
  return {
    activeLock: 1,
    highestUnlocked: 1,
    solvedLocks: [],
    viewingVictory: false,
    elapsedSeconds: 0,
    attempts: 0,
    hintsUsed: 0,
    revealedHints: {},
    selectedElementZ: 1,
    tableMode: `standard`,
    feedback: null,
    l1: { hist1: ``, hist2: ``, d1: ``, d2: ``, d3: ``, d4: `` },
    l2: { s1: ``, s2: ``, s3: ``, s4: ``, element2b: ``, reason2b: `` },
    l3: { c1: ``, c2: ``, c3: ``, c4: ``, q1: ``, q2: ``, q3: ``, q4: `` },
    l4: { a: ``, b: ``, c: ``, d: `` },
    l5: { k: ``, s: ``, al: ``, br: ``, tf1: ``, tf2: ``, tf3: ``, tf4: ``, tf5: `` },
    l6: { t1: ``, t2: ``, t3: ``, ieOrder: [], t4: ``, spike: ``, e119Class: ``, e119Charge: ``, e119Water: ``, e119Valence: `` }
  };
}

let appState = createDefaultState();
let timerInterval = null;

function formatTime(totalSec) {
  const mins = Math.floor(totalSec / 60);
  const secs = totalSec % 60;
  return `${String(mins).padStart(2, `0`)}:${String(secs).padStart(2, `0`)}`;
}

async function saveState() {
  try {
    if (window.notebookAppApi && typeof window.notebookAppApi.setAppState === `function`) {
      await window.notebookAppApi.setAppState(appState);
    }
  } catch (e) {
    // Graceful fallback if host API unavailable
  }
}

function startTimer() {
  if (timerInterval) clearInterval(timerInterval);
  timerInterval = setInterval(function () {
    if (appState.solvedLocks.length < 6) {
      appState.elapsedSeconds += 1;
      updateTelemetry();
      if (appState.elapsedSeconds % 10 === 0) {
        saveState();
      }
    }
  }, 1000);
}

function updateTelemetry() {
  const statusEl = document.getElementById(`status-readout`);
  const progressEl = document.getElementById(`progress-readout`);
  const stageEl = document.getElementById(`stage-readout`);
  const timerEl = document.getElementById(`timer-readout`);

  const solvedCount = appState.solvedLocks.length;
  if (statusEl) {
    if (solvedCount === 6) {
      statusEl.textContent = `OVERRIDE GRANTED`;
      statusEl.className = `telemetry-value accent-mint`;
    } else {
      statusEl.textContent = `LOCKDOWN ACTIVE`;
      statusEl.className = `telemetry-value accent-brass`;
    }
  }
  if (progressEl) {
    progressEl.textContent = `${solvedCount} / 6`;
  }
  if (stageEl) {
    if (appState.viewingVictory) {
      stageEl.textContent = `Exit Door Unsealed`;
    } else {
      const meta = LOCK_META[appState.activeLock - 1];
      stageEl.textContent = `Lock ${meta.id} · ${meta.title}`;
    }
  }
  if (timerEl) {
    timerEl.textContent = `${formatTime(appState.elapsedSeconds)} · ${appState.attempts} ${appState.attempts === 1 ? `try` : `tries`}`;
  }
}

function renderStepper() {
  const stepper = document.getElementById(`lock-stepper`);
  if (!stepper) return;

  let html = ``;
  for (let i = 0; i < LOCK_META.length; i++) {
    const m = LOCK_META[i];
    const isCracked = appState.solvedLocks.includes(m.id);
    const isUnlocked = m.id <= appState.highestUnlocked;
    const isActive = !appState.viewingVictory && appState.activeLock === m.id;

    let cls = `lock-step-btn`;
    if (isActive) cls += ` is-active`;
    if (isCracked) cls += ` is-cracked`;

    let iconSvg = `<svg width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" aria-hidden="true"><rect x="3" y="11" width="18" height="11" rx="2"/><path d="M7 11V7a5 5 0 0 1 10 0v4"/></svg>`;
    if (isCracked) {
      iconSvg = `<svg width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2" aria-hidden="true"><path d="M20 6 9 17l-5-5"/></svg>`;
    } else if (isUnlocked) {
      iconSvg = `<svg width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" aria-hidden="true"><rect x="3" y="11" width="18" height="11" rx="2"/><path d="M7 11V7a5 5 0 0 1 9.9-1"/></svg>`;
    }

    html += `
      <button type="button" class="${cls}" ${isUnlocked ? `` : `disabled`} onclick="selectLock(${m.id})" aria-label="Lock ${m.id}: ${m.title}">
        <span class="step-head">
          <span class="step-num">Lock 0${m.id}</span>
          <span class="step-status-icon">${iconSvg}</span>
        </span>
        <span class="step-name">${m.title}</span>
        ${isCracked ? `<span class="step-code-preview">${m.codeDisplay}</span>` : ``}
      </button>
    `;
  }
  stepper.innerHTML = html;
}

function renderLogbook() {
  const el = document.getElementById(`logbook-list`);
  if (!el) return;
  let html = ``;
  for (let i = 0; i < LOCK_META.length; i++) {
    const m = LOCK_META[i];
    const cracked = appState.solvedLocks.includes(m.id);
    html += `
      <div class="logbook-row">
        <span>Lock 0${m.id} · ${m.title}</span>
        ${cracked
          ? `<span class="logbook-code">${m.codeDisplay}</span>`
          : `<span class="logbook-sealed">SEALED</span>`}
      </div>
    `;
  }
  el.innerHTML = html;
}

function renderPeriodicTable() {
  const grid = document.getElementById(`ptable-grid`);
  if (!grid) return;
  grid.setAttribute(`data-mode`, appState.tableMode);

  let html = ``;
  for (let i = 0; i < ELEMENTS.length; i++) {
    const el = ELEMENTS[i];
    const z = el[0], sym = el[1], name = el[2], cls = el[7], blk = el[6], row = el[8], col = el[9];
    const sel = appState.selectedElementZ === z ? ` is-selected` : ``;
    html += `
      <button type="button" class="pt-cell${sel}" data-class="${cls}" data-block="${blk}"
        style="grid-row:${row};grid-column:${col};"
        onclick="inspectElement(${z})"
        aria-label="${name} (${sym}), Atomic number ${z}">
        <span class="pt-num">${z}</span>
        <span class="pt-sym">${sym}</span>
      </button>
    `;
  }
  // Placeholders for Lanthanides/Actinides in Period 6 & 7 Group 3
  html += `<div class="pt-cell is-placeholder" style="grid-row:6;grid-column:3;" aria-hidden="true"><span class="pt-num">57–71</span><span class="pt-sym">La–Lu</span></div>`;
  html += `<div class="pt-cell is-placeholder" style="grid-row:7;grid-column:3;" aria-hidden="true"><span class="pt-num">89–103</span><span class="pt-sym">Ac–Lr</span></div>`;
  html += `<div class="pt-gap-row" style="grid-row:8;"></div>`;

  grid.innerHTML = html;

  const legendArea = document.getElementById(`pt-legend-area`);
  const trendsNote = document.getElementById(`trends-overlay-note`);
  if (legendArea) {
    if (appState.tableMode === `class`) {
      legendArea.hidden = false;
      legendArea.innerHTML = `
        <span class="legend-item"><span class="legend-swatch swatch-metal"></span>Metal (M)</span>
        <span class="legend-item"><span class="legend-swatch swatch-metalloid"></span>Metalloid / Stairstep (S)</span>
        <span class="legend-item"><span class="legend-swatch swatch-nonmetal"></span>Nonmetal (N)</span>
      `;
    } else if (appState.tableMode === `block`) {
      legendArea.hidden = false;
      legendArea.innerHTML = `
        <span class="legend-item"><span class="legend-swatch swatch-metalloid"></span>s-block</span>
        <span class="legend-item"><span class="legend-swatch swatch-nonmetal"></span>p-block</span>
        <span class="legend-item"><span class="legend-swatch swatch-metal"></span>d-block</span>
        <span class="legend-item"><span class="legend-swatch swatch-fblock"></span>f-block</span>
      `;
    } else {
      legendArea.hidden = true;
      legendArea.innerHTML = ``;
    }
  }
  if (trendsNote) {
    trendsNote.hidden = appState.tableMode !== `trends`;
  }
}

function renderInspector() {
  const box = document.getElementById(`element-inspector`);
  if (!box) return;
  const el = ELEMENTS.find(function (item) { return item[0] === appState.selectedElementZ; }) || ELEMENTS[0];
  const z = el[0], sym = el[1], name = el[2], mass = el[3], period = el[4], grp = el[5], blk = el[6], cls = el[7];
  const classFull = cls === `M` ? `Metal` : (cls === `S` ? `Metalloid (Semimetal)` : `Nonmetal`);
  const grpText = grp === 0 ? `f-block series` : `Group ${grp}`;
  const twiceZ = z * 2;
  const massCmp = mass < twiceZ ? `Less than 2×Z (${twiceZ})` : (mass === twiceZ ? `Equal to 2×Z (${twiceZ})` : `Greater than 2×Z (${twiceZ})`);

  box.innerHTML = `
    <div class="inspector-header">
      <div>
        <span class="coord-label">Element Inspector · Z = ${z}</span>
        <h3 class="inspector-name">${name} (${sym})</h3>
      </div>
      <span class="badge badge-brass">${classFull}</span>
    </div>
    <div class="inspector-stats">
      <div class="stat-pair"><span class="stat-k">Atomic Mass</span><span class="stat-v">${mass} amu</span></div>
      <div class="stat-pair"><span class="stat-k">Location</span><span class="stat-v">Period ${period}, ${grpText}</span></div>
      <div class="stat-pair"><span class="stat-k">Orbital Block</span><span class="stat-v">${blk}-block</span></div>
      <div class="stat-pair"><span class="stat-k">Mass vs. 2×Z</span><span class="stat-v">${massCmp}</span></div>
    </div>
  `;
}

function setTableMode(mode) {
  appState.tableMode = mode;
  const modes = [`standard`, `class`, `block`, `trends`];
  for (let i = 0; i < modes.length; i++) {
    const btn = document.getElementById(`mode-${modes[i]}`);
    if (btn) {
      if (modes[i] === mode) btn.classList.add(`is-active`);
      else btn.classList.remove(`is-active`);
    }
  }
  renderPeriodicTable();
  saveState();
}

function inspectElement(z) {
  appState.selectedElementZ = z;
  renderPeriodicTable();
  renderInspector();
  saveState();
}

function selectLock(lockId) {
  if (lockId > appState.highestUnlocked) return;
  appState.viewingVictory = false;
  appState.activeLock = lockId;
  appState.feedback = null;
  renderAll();
  saveState();
}

function viewVictoryScreen() {
  if (appState.solvedLocks.length < 6) return;
  appState.viewingVictory = true;
  renderAll();
  saveState();
}

function toggleHint(lockId) {
  const key = `lock${lockId}`;
  if (!appState.revealedHints[key]) {
    appState.revealedHints[key] = true;
    appState.hintsUsed += 1;
  } else {
    appState.revealedHints[key] = false;
  }
  renderActiveTerminal();
  saveState();
}

function updateField(lockKey, field, value) {
  appState[lockKey][field] = value;
  appState.feedback = null;
  updateAssembledCodePreview();
  saveState();
}

function setChoice(lockKey, field, value) {
  appState[lockKey][field] = value;
  appState.feedback = null;
  renderActiveTerminal();
  saveState();
}

function toggleOrderElement(sym) {
  const arr = appState.l6.ieOrder.slice();
  const idx = arr.indexOf(sym);
  if (idx >= 0) {
    arr.splice(idx, 1);
  } else if (arr.length < 4) {
    arr.push(sym);
  }
  appState.l6.ieOrder = arr;
  appState.l6.t4 = arr.length > 0 ? arr[0].charAt(0).toUpperCase() : ``;
  appState.feedback = null;
  renderActiveTerminal();
  saveState();
}

function clearOrderElements() {
  appState.l6.ieOrder = [];
  appState.l6.t4 = ``;
  appState.feedback = null;
  renderActiveTerminal();
  saveState();
}

function getAssembledPreview(lockId) {
  if (lockId === 1) {
    const d1 = appState.l1.d1 || `_`;
    const d2 = appState.l1.d2 || `_`;
    const d3 = appState.l1.d3 || `_`;
    const d4 = appState.l1.d4 || `_`;
    return `${d1} - ${d2} - ${d3} - ${d4}`;
  }
  if (lockId === 2) {
    const s1 = appState.l2.s1 || `_`;
    const s2 = appState.l2.s2 || `_`;
    const s3 = appState.l2.s3 || `_`;
    const s4 = appState.l2.s4 || `_`;
    const el = appState.l2.element2b.trim() || `__`;
    return `${s1} - ${s2} - ${s3} - ${s4}  |  ${el}`;
  }
  if (lockId === 3) {
    const c1 = appState.l3.c1 || `_`;
    const c2 = appState.l3.c2 || `_`;
    const c3 = appState.l3.c3 || `_`;
    const c4 = appState.l3.c4 || `_`;
    const q1 = appState.l3.q1.trim() || `__`;
    const q2 = appState.l3.q2.trim() || `_`;
    const q3 = appState.l3.q3.trim() || `__`;
    const q4 = appState.l3.q4.trim() || `__`;
    return `${c1} - ${c2} - ${c3} - ${c4}  |  ${q1} - ${q2} - ${q3} - ${q4}`;
  }
  if (lockId === 4) {
    const a = appState.l4.a.trim().toUpperCase() || `_`;
    const b = appState.l4.b.trim().toUpperCase() || `_`;
    const c = appState.l4.c.trim().toUpperCase() || `_`;
    const dVal = appState.l4.d === `Sr` || appState.l4.d === `Sulfur` ? `S` : `_`;
    return `${a} - ${b} - ${c} - ${dVal}`;
  }
  if (lockId === 5) {
    const k = appState.l5.k || `__`;
    const s = appState.l5.s || `__`;
    const al = appState.l5.al || `__`;
    const br = appState.l5.br || `__`;
    return `${k} / ${s} / ${al} / ${br}`;
  }
  if (lockId === 6) {
    const t1 = appState.l6.t1.trim().toUpperCase() || `_`;
    const t2 = appState.l6.t2.trim().toUpperCase() || `_`;
    const t3 = appState.l6.t3.trim().toUpperCase() || `_`;
    const t4 = appState.l6.t4.trim().toUpperCase() || `_`;
    const sp = appState.l6.spike || `_`;
    const v = appState.l6.e119Valence || `_`;
    return `${t1}-${t2}-${t3}-${t4}  |  ${sp}  |  ${v}`;
  }
  return ``;
}

function updateAssembledCodePreview() {
  const el = document.getElementById(`assembled-code-preview`);
  if (el) {
    el.textContent = getAssembledPreview(appState.activeLock);
  }
}

function normalizeText(str) {
  return String(str || ``).trim().toLowerCase();
}

function verifyLock(lockId) {
  appState.attempts += 1;
  let passed = false;
  let errors = [];

  if (lockId === 1) {
    const h1 = normalizeText(appState.l1.hist1);
    const h2 = normalizeText(appState.l1.hist2);
    const d1 = normalizeText(appState.l1.d1);
    const d2 = normalizeText(appState.l1.d2);
    const d3 = normalizeText(appState.l1.d3);
    const d4 = normalizeText(appState.l1.d4);

    if (h1 !== `mass` && h1 !== `atomic mass`) errors.push(`Clue 1A (Blank 1): Mendeleev originally ordered elements by increasing atomic mass.`);
    if (h2 !== `number` && h2 !== `atomic number`) errors.push(`Clue 1A (Blank 2): Moseley corrected the table by ordering elements by increasing atomic number (protons).`);
    if (d1 !== `2`) errors.push(`Digit 1: Check Lithium (Li, Z=3) on the periodic table—count down from the top row for its Period.`);
    if (d2 !== `6`) errors.push(`Digit 2: Check Platinum (Pt, Z=78) on the periodic table—verify which horizontal Period row it sits in.`);
    if (d3 !== `4`) errors.push(`Digit 3: Carbon (C) is in Group 14—enter only the ones digit.`);
    if (d4 !== `1`) errors.push(`Digit 4: Compare Hydrogen (1.008 vs. 2×1=2) and Helium (4.003 vs. 2×2=4). Only strictly less than counts.`);
    passed = errors.length === 0;
  }

  if (lockId === 2) {
    const { s1, s2, s3, s4, element2b, reason2b } = appState.l2;
    const elNorm = normalizeText(element2b);
    if (s1 !== `N`) errors.push(`Sample 1 (Xenon): Nonreactive Group 18 gas and poor conductor—check its classification.`);
    if (s2 !== `S`) errors.push(`Sample 2 (Germanium): Brittle semiconductor along the stairstep line.`);
    if (s3 !== `M`) errors.push(`Sample 3 (Unknown Shiny Solid): Malleable conductor left of the stairstep.`);
    if (s4 !== `N`) errors.push(`Sample 4 (Hydrogen): Even though it sits in Group 1, it behaves as a reactive nonmetal gas.`);
    if (elNorm !== `ge` && elNorm !== `germanium`) errors.push(`Clue 2B Element: Look in the same group as Si and Pb with mass between 32.06 and 112.41 amu.`);
    if (reason2b !== `group14_4ve`) errors.push(`Clue 2B Override Question: Identify why the replacement element shares chemical properties with Si and Pb.`);
    passed = errors.length === 0;
  }

  if (lockId === 3) {
    const c1 = normalizeText(appState.l3.c1);
    const c2 = normalizeText(appState.l3.c2);
    const c3 = normalizeText(appState.l3.c3);
    const c4 = normalizeText(appState.l3.c4);
    const q1 = normalizeText(appState.l3.q1);
    const q2 = normalizeText(appState.l3.q2);
    const q3 = normalizeText(appState.l3.q3);
    const q4 = normalizeText(appState.l3.q4);

    if (c1 !== `7`) errors.push(`Character 1: Halogens (F, Br, I) are in Group 17—use the ones digit.`);
    if (c2 !== `2`) errors.push(`Character 2: Alkaline earth metals (Mg, Ca, Ba) form +2 ions in Group 2.`);
    if (c3 !== `d`) errors.push(`Character 3: Fe, Pt, and W are transition metals in the central block—enter s, p, d, or f.`);
    if (c4 !== `f`) errors.push(`Character 4: Promethium and Uranium sit in the lower block—enter s, p, d, or f.`);
    if (q1 !== `mg` && q1 !== `magnesium`) errors.push(`Inner Latch 1 ([Ne] 3s²): Period 3, Group 2, s-block.`);
    if (q2 !== `i` && q2 !== `iodine`) errors.push(`Inner Latch 2 ([Kr] 5s² 4d¹⁰ 5p⁵): Period 5, Group 17, p-block.`);
    if (q3 !== `ar` && q3 !== `argon`) errors.push(`Inner Latch 3 (Period 3, s²p⁶): Noble gas in Period 3, Group 18.`);
    if (q4 !== `sc` && q4 !== `scandium`) errors.push(`Inner Latch 4 (Period 4, s²d¹): First d-block element in Period 4.`);
    passed = errors.length === 0;
  }

  if (lockId === 4) {
    const a = normalizeText(appState.l4.a);
    const b = normalizeText(appState.l4.b);
    const c = normalizeText(appState.l4.c);
    const d = normalizeText(appState.l4.d);

    if (a !== `n`) errors.push(`Clue 4A (Period 3): Radius decreases left-to-right across Period 3. Select the largest element among Na, Mg, Si, and S.`);
    if (b !== `b`) errors.push(`Clue 4B (Group 17): Radius increases going down a group. Compare F vs. Br.`);
    if (c !== `k`) errors.push(`Clue 4C (Noble Gas Spheres): Between He, Kr, and Rn, identify which element corresponds to the middle-sized sphere.`);
    if (appState.l4.d !== `Sr`) errors.push(`Clue 4D (Coordinate Battle): Period 5, Group 2 (Strontium) has 5 shells vs. Period 3, Group 16 (Sulfur) with 3 shells. Select the larger atom.`);
    passed = errors.length === 0;
  }

  if (lockId === 5) {
    const { k, s, al, br, tf1, tf2, tf3, tf4, tf5 } = appState.l5;
    if (k !== `+1`) errors.push(`Clue 5A (Potassium): Group 1 metal loses 1 valence electron.`);
    if (s !== `-2`) errors.push(`Clue 5A (Sulfur): Group 16 nonmetal gains 2 electrons for an octet.`);
    if (al !== `+3`) errors.push(`Clue 5A (Aluminum): Group 13 metal loses 3 valence electrons.`);
    if (br !== `-1`) errors.push(`Clue 5A (Bromine): Group 17 halogen gains 1 electron.`);
    if (tf1 !== `true` || tf2 !== `true` || tf3 !== `true` || tf4 !== `true` || tf5 !== `true`) {
      errors.push(`Clue 5B Diagnostics: Re-examine each ionic radius & octet statement carefully—every diagnostic claim must be accurately validated.`);
    }
    passed = errors.length === 0;
  }

  if (lockId === 6) {
    const t1 = normalizeText(appState.l6.t1);
    const t2 = normalizeText(appState.l6.t2);
    const t3 = normalizeText(appState.l6.t3);
    const t4 = normalizeText(appState.l6.t4);
    const orderStr = appState.l6.ieOrder.join(`,`);
    const sp = normalizeText(appState.l6.spike);
    const { e119Class, e119Charge, e119Water, e119Valence } = appState.l6;

    if (t1 !== `f`) errors.push(`Clue 6A-1: Between F and Br, which has higher 1st IE and higher electronegativity?`);
    if (t2 !== `n`) errors.push(`Clue 6A-2: Between N and Bi, ionization energy is higher toward the top of Group 15.`);
    if (t3 !== `c`) errors.push(`Clue 6A-3: Between F and C, which has the lower electronegativity?`);
    if (orderStr !== `Cs,K,Na,Li` || t4 !== `c`) errors.push(`Clue 6A-4: Order Cs, Li, K, Na from smallest to largest ionization energy (bottom-to-top up Group 1).`);
    if (sp !== `2`) errors.push(`Clue 6B (Ionization Spike): Look at the massive jump after the 2nd IE (1,451 → 7,733 kJ/mol). How many valence electrons are lost before the noble-gas core?`);
    if (e119Class !== `Metal` || e119Charge !== `+1` || e119Water !== `more_violent` || normalizeText(e119Valence) !== `1`) {
      errors.push(`Clue 6C (Element 119): Check Group 1 properties below Francium—classification, ion charge, reactivity vs. K, and valence electron count.`);
    }
    passed = errors.length === 0;
  }

  if (passed) {
    if (!appState.solvedLocks.includes(lockId)) {
      appState.solvedLocks.push(lockId);
    }
    if (lockId < 6 && appState.highestUnlocked < lockId + 1) {
      appState.highestUnlocked = lockId + 1;
    }
    appState.feedback = {
      type: `success`,
      title: `Lock 0${lockId} Override Accepted`,
      messages: [getSuccessTakeaway(lockId)]
    };
  } else {
    appState.feedback = {
      type: `error`,
      title: `Containment Latch Rejected Code`,
      messages: errors
    };
  }

  renderAll();
  saveState();
}

function getSuccessTakeaway(lockId) {
  const map = {
    1: `Archive authenticated (Code 2-6-4-1). Moseley’s modern periodic law orders elements by atomic number (Z), fixing Mendeleev’s mass anomalies.`,
    2: `Laser grid bypassed (N-S-M-N · Germanium). Elements in Group 14 share 4 valence electrons, giving Ge semiconductor properties matching Si.`,
    3: `Quantum safe unlatched (7-2-d-f · Mg-I-Ar-Sc). Group numbers and orbital blocks (s, p, d, f) form a direct coordinate map for electron configurations.`,
    4: `Accelerator calibrated (N-B-K-S: Na, Br, Kr, Sr). Atomic radius grows down a group (more shells) and shrinks left-to-right (stronger nuclear pull).`,
    5: `Plasma core stabilized (+1 / -2 / +3 / -1). Cations shrink by losing an outer shell; anions expand from electron-electron repulsion.`,
    6: `Master override complete (F-N-C-C | 2 | 1). All containment barriers are down—Dr. Mendeleev’s exit door is unsealed!`
  };
  return map[lockId] || `Stage verified.`;
}

function getHintText(lockId) {
  const hints = {
    1: `Use the Element Inspector on the right! Click Li, Pt, C, H, and He to read their exact Period, Group, and Mass vs. 2×Z comparison.`,
    2: `Toggle the Periodic Table to "Metal / Nonmetal" mode to trace the stairstep line. Hydrogen (Z=1) is a nonmetal exception sitting in Group 1.`,
    3: `Toggle the Periodic Table to "s / p / d / f Blocks" mode. For Clue 3B, count the highest principal quantum number (Period) and valence subshell.`,
    4: `Toggle "Periodic Trends" on the Periodic Table. Remember: Period 5 elements have 5 electron shells compared to Period 3’s 3 shells.`,
    5: `Metals lose valence electrons to form positive cations; nonmetals gain electrons to reach 8 valence electrons (an octet), forming negative anions.`,
    6: `Top-right nonmetals (excluding noble gases) peak in both Ionization Energy and Electronegativity. Element 119 sits in Group 1 directly beneath Francium.`
  };
  return hints[lockId] || ``;
}

function renderActiveTerminal() {
  const mount = document.getElementById(`lock-terminal-mount`);
  if (!mount) return;

  if (appState.viewingVictory && appState.solvedLocks.length === 6) {
    mount.innerHTML = renderVictoryHtml();
    return;
  }

  const id = appState.activeLock;
  const meta = LOCK_META[id - 1];
  const isSolved = appState.solvedLocks.includes(id);
  const hintOpen = !!appState.revealedHints[`lock${id}`];

  let bodyHtml = ``;
  if (id === 1) bodyHtml = renderLock1Clues();
  if (id === 2) bodyHtml = renderLock2Clues();
  if (id === 3) bodyHtml = renderLock3Clues();
  if (id === 4) bodyHtml = renderLock4Clues();
  if (id === 5) bodyHtml = renderLock5Clues();
  if (id === 6) bodyHtml = renderLock6Clues();

  let feedbackHtml = ``;
  if (appState.feedback) {
    const f = appState.feedback;
    const cls = f.type === `success` ? `is-success` : `is-error`;
    const listItems = f.messages.map(function (m) { return `<div>${m}</div>`; }).join(``);
    feedbackHtml = `
      <div class="feedback-banner ${cls}" role="alert">
        <div class="feedback-title">${f.title}</div>
        ${listItems}
      </div>
    `;
  }

  let hintHtml = ``;
  if (hintOpen) {
    hintHtml = `
      <div class="feedback-banner is-hint">
        <div class="feedback-title">Laboratory Hint · Lock 0${id}</div>
        <div>${getHintText(id)}</div>
      </div>
    `;
  }

  let nextActionHtml = ``;
  if (isSolved && id < 6) {
    nextActionHtml = `<button type="button" class="btn btn-primary" onclick="selectLock(${id + 1})">Proceed to Lock 0${id + 1} →</button>`;
  } else if (isSolved && id === 6) {
    nextActionHtml = `<button type="button" class="btn btn-primary" onclick="viewVictoryScreen()">Open Exit Vault Door →</button>`;
  }

  mount.innerHTML = `
    <div class="panel">
      <div>
        <p class="coord-label">Lock 0${id} of 06 · ${meta.topic}</p>
        <h2 class="section-heading">${meta.title}</h2>
      </div>

      ${bodyHtml}

      <div class="observation-well">
        <div>
          <span class="telemetry-label">Assembled Security Code</span>
          <div class="assembled-code-display" id="assembled-code-preview">${getAssembledPreview(id)}</div>
        </div>
        ${isSolved ? `<span class="badge badge-mint">LOCK CRACKED</span>` : `<span class="badge badge-brass">AWAITING OVERRIDE</span>`}
      </div>

      ${hintHtml}
      ${feedbackHtml}

      <div class="btn-row">
        <button type="button" class="btn btn-primary" onclick="verifyLock(${id})">
          ${isSolved ? `Re-Verify Lock 0${id}` : `Verify & Unlock Lock 0${id}`}
        </button>
        <button type="button" class="btn btn-secondary" onclick="toggleHint(${id})">
          ${hintOpen ? `Hide Hint` : `Inspect Clue Hint`}
        </button>
        ${nextActionHtml}
      </div>
    </div>
  `;
}

function renderLock1Clues() {
  const s = appState.l1;
  return `
    <div class="goal-banner">
      <strong>Goal:</strong> Unlock the historical security terminal using a <strong>4-digit code</strong> after restoring the archival log.
    </div>
    <div class="clue-stack">
      <div class="clue-card">
        <div class="clue-header">
          <h3 class="clue-title">Clue 1A · Archival History Log</h3>
          <span class="badge">Fill-in-the-blank</span>
        </div>
        <div class="inline-prose-blank">
          “The periodic table began with Mendeleev organizing elements by increasing atomic <strong>[Blank 1]</strong>, which was later corrected by Moseley to organize them by increasing atomic <strong>[Blank 2]</strong> (protons), establishing the modern periodic law.”
          <div class="inline-blank-grid">
            <div class="field-group">
              <label class="field-label" for="l1-hist1">Blank 1 (Mendeleev)</label>
              <input id="l1-hist1" type="text" class="vault-input" value="${s.hist1}" oninput="updateField('l1','hist1',this.value)" placeholder="Enter term…">
            </div>
            <div class="field-group">
              <label class="field-label" for="l1-hist2">Blank 2 (Moseley)</label>
              <input id="l1-hist2" type="text" class="vault-input" value="${s.hist2}" oninput="updateField('l1','hist2',this.value)" placeholder="Enter term…">
            </div>
          </div>
        </div>
      </div>

      <div class="clue-card">
        <div class="clue-header">
          <h3 class="clue-title">Clue 1B · Map Coordinates (4-Digit Code)</h3>
          <span class="badge">Periodic Table Lookup</span>
        </div>
        <div class="input-grid">
          <div class="field-group">
            <label class="field-label" for="l1-d1">Digit 1 · Period of Lithium (Li)</label>
            <input id="l1-d1" type="text" inputmode="numeric" maxlength="2" class="vault-input" value="${s.d1}" oninput="updateField('l1','d1',this.value)">
          </div>
          <div class="field-group">
            <label class="field-label" for="l1-d2">Digit 2 · Period of Platinum (Pt)</label>
            <input id="l1-d2" type="text" inputmode="numeric" maxlength="2" class="vault-input" value="${s.d2}" oninput="updateField('l1','d2',this.value)">
          </div>
          <div class="field-group">
            <label class="field-label" for="l1-d3">Digit 3 · Group of Carbon (ones digit)</label>
            <input id="l1-d3" type="text" inputmode="numeric" maxlength="2" class="vault-input" value="${s.d3}" oninput="updateField('l1','d3',this.value)">
          </div>
          <div class="field-group">
            <label class="field-label" for="l1-d4">Digit 4 · Count where Mass &lt; 2×Z</label>
            <input id="l1-d4" type="text" inputmode="numeric" maxlength="2" class="vault-input" value="${s.d4}" oninput="updateField('l1','d4',this.value)">
          </div>
        </div>
      </div>
    </div>
  `;
}

function renderLock2Clues() {
  const s = appState.l2;
  const samples = [
    { key: `s1`, title: `Sample 1 · Xenon (Xe)`, desc: `A nonreactive gas used in strobe lights that is a poor conductor of heat and electricity, located on the far right in Group 18.` },
    { key: `s2`, title: `Sample 2 · Germanium (Ge)`, desc: `Located directly along the stairstep line; acts as a brittle semiconductor.` },
    { key: `s3`, title: `Sample 3 · Unknown Shiny Solid`, desc: `A silvery solid that can be hammered into thin sheets (malleable) and conducts electricity well, located to the left of the stairstep (also matches Barium & Tungsten).` },
    { key: `s4`, title: `Sample 4 · Hydrogen (H)`, desc: `Located in Group 1, Period 1, above the stairstep, yet behaves as a reactive gas at room temperature.` }
  ];

  let sampleHtml = ``;
  for (let i = 0; i < samples.length; i++) {
    const sp = samples[i];
    const val = s[sp.key];
    sampleHtml += `
      <div class="sample-row">
        <div class="sample-top">
          <span class="sample-name">${sp.title}</span>
          <div class="choice-pill-group" role="group" aria-label="Classify ${sp.title}">
            <button type="button" class="choice-btn ${val === `M` ? `is-selected` : ``}" onclick="setChoice('l2','${sp.key}','M')">M · Metal</button>
            <button type="button" class="choice-btn ${val === `S` ? `is-selected` : ``}" onclick="setChoice('l2','${sp.key}','S')">S · Metalloid</button>
            <button type="button" class="choice-btn ${val === `N` ? `is-selected` : ``}" onclick="setChoice('l2','${sp.key}','N')">N · Nonmetal</button>
          </div>
        </div>
        <p class="sample-desc">${sp.desc}</p>
      </div>
    `;
  }

  return `
    <div class="goal-banner">
      <strong>Goal:</strong> Bypass the laser grid by sorting samples into a <strong>4-letter code</strong> (M = Metal, N = Nonmetal, S = Metalloid) and identifying the circuit replacement element.
    </div>
    <div class="clue-stack">
      <div class="clue-card">
        <div class="clue-header">
          <h3 class="clue-title">Clue 2A · Containment Tray Sample Analysis</h3>
          <span class="badge">M / S / N Sorting</span>
        </div>
        <div class="sample-list">${sampleHtml}</div>
      </div>

      <div class="clue-card">
        <div class="clue-header">
          <h3 class="clue-title">Clue 2B · Semiconductor Replacement &amp; Override</h3>
          <span class="badge">Group Properties</span>
        </div>
        <p class="clue-copy">
          A circuit board requires an element with chemical behavior similar to <strong>Silicon (Si)</strong> and <strong>Lead (Pb)</strong>, with an atomic mass greater than <strong>Sulfur (32.06 amu)</strong> and less than <strong>Cadmium (112.41 amu)</strong>.
        </p>
        <div class="input-grid">
          <div class="field-group">
            <label class="field-label" for="l2-el">Replacement Element (Symbol or Name)</label>
            <input id="l2-el" type="text" class="vault-input" value="${s.element2b}" oninput="updateField('l2','element2b',this.value)" placeholder="Symbol or element name…">
          </div>
          <div class="field-group">
            <label class="field-label" for="l2-reason">Bonus Security Question · Why similar?</label>
            <select id="l2-reason" class="vault-select" onchange="updateField('l2','reason2b',this.value)">
              <option value="">Select explanation…</option>
              <option value="same_period" ${s.reason2b === `same_period` ? `selected` : ``}>Same horizontal period with identical atomic radii</option>
              <option value="group14_4ve" ${s.reason2b === `group14_4ve` ? `selected` : ``}>Same vertical group (Group 14) with 4 valence electrons</option>
              <option value="same_shells" ${s.reason2b === `same_shells` ? `selected` : ``}>Identical number of occupied electron energy levels</option>
              <option value="same_neutrons" ${s.reason2b === `same_neutrons` ? `selected` : ``}>Equal neutron-to-proton stability ratio</option>
            </select>
          </div>
        </div>
      </div>
    </div>
  `;
}

function renderLock3Clues() {
  const s = appState.l3;
  return `
    <div class="goal-banner">
      <strong>Goal:</strong> Decode the quantum safe using a <strong>4-character alphanumeric code</strong> and unlock the inner latch with 4 element symbols.
    </div>
    <div class="clue-stack">
      <div class="clue-card">
        <div class="clue-header">
          <h3 class="clue-title">Clue 3A · Family Identification</h3>
          <span class="badge">Group &amp; Block Cipher</span>
        </div>
        <div class="input-grid">
          <div class="field-group">
            <label class="field-label" for="l3-c1">Char 1 · Halogens (F, Br, I — ones digit)</label>
            <input id="l3-c1" type="text" maxlength="2" class="vault-input" value="${s.c1}" oninput="updateField('l3','c1',this.value)">
          </div>
          <div class="field-group">
            <label class="field-label" for="l3-c2">Char 2 · Alkaline Earth (Mg, Ca, Ba — +2 ions)</label>
            <input id="l3-c2" type="text" maxlength="2" class="vault-input" value="${s.c2}" oninput="updateField('l3','c2',this.value)">
          </div>
          <div class="field-group">
            <label class="field-label" for="l3-c3">Char 3 · Fe, Pt, W block (s, p, d, or f)</label>
            <select id="l3-c3" class="vault-select" onchange="updateField('l3','c3',this.value)">
              <option value="">Block…</option>
              <option value="s" ${s.c3 === `s` ? `selected` : ``}>s</option>
              <option value="p" ${s.c3 === `p` ? `selected` : ``}>p</option>
              <option value="d" ${s.c3 === `d` ? `selected` : ``}>d</option>
              <option value="f" ${s.c3 === `f` ? `selected` : ``}>f</option>
            </select>
          </div>
          <div class="field-group">
            <label class="field-label" for="l3-c4">Char 4 · Pm &amp; U block (s, p, d, or f)</label>
            <select id="l3-c4" class="vault-select" onchange="updateField('l3','c4',this.value)">
              <option value="">Block…</option>
              <option value="s" ${s.c4 === `s` ? `selected` : ``}>s</option>
              <option value="p" ${s.c4 === `p` ? `selected` : ``}>p</option>
              <option value="d" ${s.c4 === `d` ? `selected` : ``}>d</option>
              <option value="f" ${s.c4 === `f` ? `selected` : ``}>f</option>
            </select>
          </div>
        </div>
      </div>

      <div class="clue-card">
        <div class="clue-header">
          <h3 class="clue-title">Clue 3B · Quantum Address Decoder (Inner Latch)</h3>
          <span class="badge">Electron Configuration</span>
        </div>
        <div class="input-grid">
          <div class="field-group">
            <label class="field-label" for="l3-q1">[Ne] 3s² → Symbol</label>
            <input id="l3-q1" type="text" maxlength="4" class="vault-input" value="${s.q1}" oninput="updateField('l3','q1',this.value)">
          </div>
          <div class="field-group">
            <label class="field-label" for="l3-q2">[Kr] 5s² 4d¹⁰ 5p⁵ → Symbol</label>
            <input id="l3-q2" type="text" maxlength="4" class="vault-input" value="${s.q2}" oninput="updateField('l3','q2',this.value)">
          </div>
          <div class="field-group">
            <label class="field-label" for="l3-q3">Valence s²p⁶ (Period 3) → Symbol</label>
            <input id="l3-q3" type="text" maxlength="4" class="vault-input" value="${s.q3}" oninput="updateField('l3','q3',this.value)">
          </div>
          <div class="field-group">
            <label class="field-label" for="l3-q4">Valence s²d¹ (Period 4) → Symbol</label>
            <input id="l3-q4" type="text" maxlength="4" class="vault-input" value="${s.q4}" oninput="updateField('l3','q4',this.value)">
          </div>
        </div>
      </div>
    </div>
  `;
}

function renderLock4Clues() {
  const s = appState.l4;
  return `
    <div class="goal-banner">
      <strong>Goal:</strong> Calibrate the particle accelerator by entering a <strong>4-letter element code</strong> (the <strong>first letter</strong> of each winning element).
    </div>
    <div class="clue-stack">
      <div class="clue-card">
        <div class="clue-header">
          <h3 class="clue-title">Clue 4A · Period 3 Showdown</h3>
          <span class="badge">Effective Nuclear Charge</span>
        </div>
        <p class="clue-copy">Among <strong>Mg, Si, S, and Na</strong>, identify the element with the <strong>LARGEST</strong> atomic radius. (Atomic radius decreases left-to-right across a period as increasing nuclear charge pulls the same energy levels closer).</p>
        <div class="choice-pill-group">
          <button type="button" class="choice-btn ${s.a === `N` ? `is-selected` : ``}" onclick="setChoice('l4','a','N')">N · Sodium (Na)</button>
          <button type="button" class="choice-btn ${s.a === `M` ? `is-selected` : ``}" onclick="setChoice('l4','a','M')">M · Magnesium (Mg)</button>
          <button type="button" class="choice-btn ${s.a === `S` ? `is-selected` : ``}" onclick="setChoice('l4','a','S')">S · Silicon / Sulfur</button>
        </div>
      </div>

      <div class="clue-card">
        <div class="clue-header">
          <h3 class="clue-title">Clue 4B · Group 17 Showdown</h3>
          <span class="badge">Energy Shells</span>
        </div>
        <p class="clue-copy">Between <strong>Fluorine (F)</strong> and <strong>Bromine (Br)</strong>, identify the element with the <strong>LARGER</strong> atomic radius.</p>
        <div class="choice-pill-group">
          <button type="button" class="choice-btn ${s.b === `F` ? `is-selected` : ``}" onclick="setChoice('l4','b','F')">F · Fluorine (F)</button>
          <button type="button" class="choice-btn ${s.b === `B` ? `is-selected` : ``}" onclick="setChoice('l4','b','B')">B · Bromine (Br)</button>
        </div>
      </div>

      <div class="clue-card">
        <div class="clue-header">
          <h3 class="clue-title">Clue 4C · Noble Gas Spheres</h3>
          <span class="badge">Identify Middle Sphere</span>
        </div>
        <p class="clue-copy">Three unlabeled spheres represent <strong>Helium, Krypton, and Radon</strong>. Identify which element is represented by the <strong>middle-sized sphere</strong> to extract its first letter.</p>
        <div class="visual-well">
          <div class="sphere-stage" aria-label="Three unlabeled noble gas spheres of small, medium, and large radii">
            <div class="sphere-option" style="cursor:default;">
              <svg width="36" height="36" viewBox="0 0 36 36" aria-hidden="true"><circle cx="18" cy="18" r="10" fill="var(--tertiary)" fill-opacity="0.25" stroke="var(--tertiary)" stroke-width="1.5"/></svg>
              <span class="sphere-label">Sphere I (Smallest)</span>
            </div>
            <div class="sphere-option" style="cursor:default;">
              <svg width="64" height="64" viewBox="0 0 64 64" aria-hidden="true"><circle cx="32" cy="32" r="24" fill="var(--primary)" fill-opacity="0.25" stroke="var(--primary)" stroke-width="1.5"/></svg>
              <span class="sphere-label">Sphere II (Middle)</span>
            </div>
            <div class="sphere-option" style="cursor:default;">
              <svg width="92" height="92" viewBox="0 0 92 92" aria-hidden="true"><circle cx="46" cy="46" r="38" fill="var(--tertiary)" fill-opacity="0.25" stroke="var(--tertiary)" stroke-width="1.5"/></svg>
              <span class="sphere-label">Sphere III (Largest)</span>
            </div>
          </div>
          <div class="choice-pill-group">
            <button type="button" class="choice-btn ${s.c === `H` ? `is-selected` : ``}" onclick="setChoice('l4','c','H')">H · Helium (He)</button>
            <button type="button" class="choice-btn ${s.c === `K` ? `is-selected` : ``}" onclick="setChoice('l4','c','K')">K · Krypton (Kr)</button>
            <button type="button" class="choice-btn ${s.c === `R` ? `is-selected` : ``}" onclick="setChoice('l4','c','R')">R · Radon (Rn)</button>
          </div>
        </div>
      </div>

      <div class="clue-card">
        <div class="clue-header">
          <h3 class="clue-title">Clue 4D · Coordinate Battle</h3>
          <span class="badge">Shell Count vs. +20 Z</span>
        </div>
        <p class="clue-copy">Compare <strong>Period 5, Group 2 (Strontium)</strong> vs. <strong>Period 3, Group 16 (Sulfur)</strong>. Identify the element with the <strong>LARGER</strong> atomic radius. (Note: knowing only that Z is +20 greater is NOT enough without knowing periods &amp; groups).</p>
        <div class="choice-pill-group">
          <button type="button" class="choice-btn ${s.d === `Sr` ? `is-selected` : ``}" onclick="setChoice('l4','d','Sr')">S · Strontium (Period 5, Group 2)</button>
          <button type="button" class="choice-btn ${s.d === `Sulfur` ? `is-selected` : ``}" onclick="setChoice('l4','d','Sulfur')">S · Sulfur (Period 3, Group 16)</button>
        </div>
      </div>
    </div>
  `;
}

function renderLock5Clues() {
  const s = appState.l5;
  const charges = [`+1`, `+2`, `+3`, `-1`, `-2`, `-3`];
  function chargeSelect(id, field, val) {
    let opts = `<option value="">Charge…</option>`;
    for (let i = 0; i < charges.length; i++) {
      opts += `<option value="${charges[i]}" ${val === charges[i] ? `selected` : ``}>${charges[i]}</option>`;
    }
    return `<select id="${id}" class="vault-select" onchange="updateField('l5','${field}',this.value)">${opts}</select>`;
  }

  const tfItems = [
    { key: `tf1`, text: `When Mg becomes Mg²⁺, its radius shrinks because it loses its outer 3rd energy level.` },
    { key: `tf2`, text: `When P becomes P³⁻, its radius expands due to increased electron-electron repulsion in the valence shell.` },
    { key: `tf3`, text: `Between isoelectronic Na⁺ and F⁻, F⁻ is larger because it has fewer protons pulling on the same 10 electrons.` },
    { key: `tf4`, text: `Between Cl⁻ and Br⁻, Br⁻ has a larger ionic radius because it has more occupied electron shells.` },
    { key: `tf5`, text: `Neon rarely forms ions because it already has a complete octet, whereas Fluorine and Sodium are only 1 electron away from a stable octet.` }
  ];

  let tfHtml = ``;
  for (let i = 0; i < tfItems.length; i++) {
    const item = tfItems[i];
    const v = s[item.key];
    tfHtml += `
      <div class="sample-row">
        <div class="sample-top">
          <span class="sample-desc" style="color:var(--on-surface);flex:1;">${item.text}</span>
          <div class="choice-pill-group">
            <button type="button" class="choice-btn ${v === `true` ? `is-selected` : ``}" onclick="setChoice('l5','${item.key}','true')">True</button>
            <button type="button" class="choice-btn ${v === `false` ? `is-selected` : ``}" onclick="setChoice('l5','${item.key}','false')">False</button>
          </div>
        </div>
      </div>
    `;
  }

  return `
    <div class="goal-banner">
      <strong>Goal:</strong> Stabilize the plasma core with a <strong>4-character charge code</strong> and validate all 5 size-comparison diagnostics.
    </div>
    <div class="clue-stack">
      <div class="clue-card">
        <div class="clue-header">
          <h3 class="clue-title">Clue 5A · Octet Ion Formation</h3>
          <span class="badge">Common Ion Charges</span>
        </div>
        <div class="input-grid">
          <div class="field-group">
            <label class="field-label" for="l5-k">Potassium (K) loses 1 e⁻</label>
            ${chargeSelect(`l5-k`, `k`, s.k)}
          </div>
          <div class="field-group">
            <label class="field-label" for="l5-s">Sulfur (S) gains 2 e⁻</label>
            ${chargeSelect(`l5-s`, `s`, s.s)}
          </div>
          <div class="field-group">
            <label class="field-label" for="l5-al">Aluminum (Al) loses 3 e⁻</label>
            ${chargeSelect(`l5-al`, `al`, s.al)}
          </div>
          <div class="field-group">
            <label class="field-label" for="l5-br">Bromine (Br) gains 1 e⁻</label>
            ${chargeSelect(`l5-br`, `br`, s.br)}
          </div>
        </div>
      </div>

      <div class="clue-card">
        <div class="clue-header">
          <h3 class="clue-title">Clue 5B · Size Comparison Diagnostics</h3>
          <span class="badge">True / False Check</span>
        </div>
        <div class="sample-list">${tfHtml}</div>
      </div>
    </div>
  `;
}

function renderLock6Clues() {
  const s = appState.l6;
  const group1List = [`Cs`, `Li`, `K`, `Na`];
  let poolBtns = ``;
  for (let i = 0; i < group1List.length; i++) {
    const sym = group1List[i];
    const picked = s.ieOrder.includes(sym);
    poolBtns += `<button type="button" class="choice-btn ${picked ? `is-selected` : ``}" onclick="toggleOrderElement('${sym}')">${sym}</button>`;
  }

  return `
    <div class="goal-banner">
      <strong>Goal:</strong> Enter the <strong>3-part master override code</strong> (Trend Extremes · Ionization Spike · Element 119) to unseal the exit door!
    </div>
    <div class="clue-stack">
      <div class="clue-card">
        <div class="clue-header">
          <h3 class="clue-title">Clue 6A · Trend Extremes (4 Letters)</h3>
          <span class="badge">IE &amp; Electronegativity</span>
        </div>
        <div class="input-grid">
          <div class="field-group">
            <label class="field-label" for="l6-t1">1. Higher 1st IE &amp; EN: F vs. Br</label>
            <select id="l6-t1" class="vault-select" onchange="updateField('l6','t1',this.value)">
              <option value="">Select…</option>
              <option value="F" ${s.t1 === `F` ? `selected` : ``}>F (Fluorine)</option>
              <option value="B" ${s.t1 === `B` ? `selected` : ``}>B (Bromine)</option>
            </select>
          </div>
          <div class="field-group">
            <label class="field-label" for="l6-t2">2. Higher IE: N vs. Bi</label>
            <select id="l6-t2" class="vault-select" onchange="updateField('l6','t2',this.value)">
              <option value="">Select…</option>
              <option value="N" ${s.t2 === `N` ? `selected` : ``}>N (Nitrogen)</option>
              <option value="B" ${s.t2 === `B` ? `selected` : ``}>B (Bismuth)</option>
            </select>
          </div>
          <div class="field-group">
            <label class="field-label" for="l6-t3">3. Lower EN: F vs. C</label>
            <select id="l6-t3" class="vault-select" onchange="updateField('l6','t3',this.value)">
              <option value="">Select…</option>
              <option value="F" ${s.t3 === `F` ? `selected` : ``}>F (Fluorine)</option>
              <option value="C" ${s.t3 === `C` ? `selected` : ``}>C (Carbon)</option>
            </select>
          </div>
        </div>

        <div class="order-stage">
          <span class="field-label">4. Click to order Cs, Li, K, Na from SMALLEST → LARGEST Ionization Energy (takes 1st letter of smallest IE)</span>
          <div class="order-pool">
            ${poolBtns}
            <button type="button" class="btn btn-secondary btn-sm" onclick="clearOrderElements()">Clear Order</button>
          </div>
          <div class="order-slots">
            <div class="order-slot"><span class="order-slot-caption">1st (Smallest)</span><span class="order-slot-val">${s.ieOrder[0] || `—`}</span></div>
            <div class="order-slot"><span class="order-slot-caption">2nd</span><span class="order-slot-val">${s.ieOrder[1] || `—`}</span></div>
            <div class="order-slot"><span class="order-slot-caption">3rd</span><span class="order-slot-val">${s.ieOrder[2] || `—`}</span></div>
            <div class="order-slot"><span class="order-slot-caption">4th (Largest)</span><span class="order-slot-val">${s.ieOrder[3] || `—`}</span></div>
          </div>
        </div>
      </div>

      <div class="clue-card">
        <div class="clue-header">
          <h3 class="clue-title">Clue 6B · The Ionization Spike (Magnesium)</h3>
          <span class="badge">Core Electron Cliff</span>
        </div>
        <p class="clue-copy">
          <strong>Magnesium</strong> has a 1st IE of <strong>738 kJ/mol</strong> and a 2nd IE of <strong>1,451 kJ/mol</strong>, followed by a massive jump to <strong>7,733 kJ/mol</strong> for its 3rd IE. Removing the 2nd electron from Lithium also takes vastly more energy than removing the 4th electron from Carbon.
        </p>
        <div class="visual-well">
          <svg viewBox="0 0 420 120" width="100%" height="120" aria-label="Magnesium ionization energy jump chart">
            <line x1="20" y1="100" x2="400" y2="100" stroke="var(--outline-variant)" stroke-width="1"/>
            <rect x="45" y="90" width="70" height="10" rx="2" fill="var(--tertiary)"/>
            <text x="80" y="83" text-anchor="middle" fill="var(--on-surface)" font-family="JetBrains Mono" font-size="11">738 kJ/mol</text>
            <text x="80" y="114" text-anchor="middle" fill="var(--on-surface-variant)" font-family="JetBrains Mono" font-size="10">1st IE</text>

            <rect x="165" y="81" width="70" height="19" rx="2" fill="var(--tertiary)"/>
            <text x="200" y="74" text-anchor="middle" fill="var(--on-surface)" font-family="JetBrains Mono" font-size="11">1,451 kJ/mol</text>
            <text x="200" y="114" text-anchor="middle" fill="var(--on-surface-variant)" font-family="JetBrains Mono" font-size="10">2nd IE</text>

            <rect x="285" y="18" width="70" height="82" rx="2" fill="var(--primary)"/>
            <text x="320" y="13" text-anchor="middle" fill="var(--primary)" font-family="JetBrains Mono" font-size="11" font-weight="600">7,733 kJ/mol</text>
            <text x="320" y="114" text-anchor="middle" fill="var(--primary)" font-family="JetBrains Mono" font-size="10">3rd IE (Core)</text>
          </svg>
        </div>
        <div class="field-group" style="max-width:340px;">
          <label class="field-label" for="l6-spike">Valence electrons Mg loses before hitting noble-gas core</label>
          <input id="l6-spike" type="text" inputmode="numeric" maxlength="2" class="vault-input" value="${s.spike}" oninput="updateField('l6','spike',this.value)">
        </div>
      </div>

      <div class="clue-card">
        <div class="clue-header">
          <h3 class="clue-title">Clue 6C · Mendeleev’s Prediction — Element 119</h3>
          <span class="badge">Below Francium (Group 1)</span>
        </div>
        <p class="clue-copy">Suppose a newly synthesized superheavy element (<strong>Element 119</strong>) is placed directly below <strong>Francium (Fr)</strong> in Group 1. Predict its properties to generate the final digit.</p>
        <div class="input-grid">
          <div class="field-group">
            <label class="field-label" for="l6-class">Classification</label>
            <select id="l6-class" class="vault-select" onchange="updateField('l6','e119Class',this.value)">
              <option value="">Select…</option>
              <option value="Metal" ${s.e119Class === `Metal` ? `selected` : ``}>Metal</option>
              <option value="Metalloid" ${s.e119Class === `Metalloid` ? `selected` : ``}>Metalloid</option>
              <option value="Nonmetal" ${s.e119Class === `Nonmetal` ? `selected` : ``}>Nonmetal</option>
            </select>
          </div>
          <div class="field-group">
            <label class="field-label" for="l6-charge">Most Common Ion Charge</label>
            <select id="l6-charge" class="vault-select" onchange="updateField('l6','e119Charge',this.value)">
              <option value="">Select…</option>
              <option value="+1" ${s.e119Charge === `+1` ? `selected` : ``}>+1</option>
              <option value="+2" ${s.e119Charge === `+2` ? `selected` : ``}>+2</option>
              <option value="-1" ${s.e119Charge === `-1` ? `selected` : ``}>-1</option>
            </select>
          </div>
          <div class="field-group">
            <label class="field-label" for="l6-water">Water Reactivity vs. Potassium (K)</label>
            <select id="l6-water" class="vault-select" onchange="updateField('l6','e119Water',this.value)">
              <option value="">Select…</option>
              <option value="more_violent" ${s.e119Water === `more_violent` ? `selected` : ``}>More violent / faster (lower IE)</option>
              <option value="less_reactive" ${s.e119Water === `less_reactive` ? `selected` : ``}>Less reactive / slower (higher IE)</option>
            </select>
          </div>
          <div class="field-group">
            <label class="field-label" for="l6-val">Number of Valence Electrons (Final Digit)</label>
            <input id="l6-val" type="text" inputmode="numeric" maxlength="2" class="vault-input" value="${s.e119Valence}" oninput="updateField('l6','e119Valence',this.value)">
          </div>
        </div>
      </div>
    </div>
  `;
}

function renderVictoryHtml() {
  let rows = ``;
  for (let i = 0; i < LOCK_META.length; i++) {
    const m = LOCK_META[i];
    rows += `
      <tr>
        <td>Lock 0${m.id} · ${m.title}</td>
        <td>${m.topic}</td>
        <td class="num diff-col">${m.codeDisplay}</td>
      </tr>
    `;
  }
  return `
    <div class="panel victory-panel">
      <div>
        <p class="coord-label" style="color:var(--positive);">Containment Breach Cleared · Exit Door Unsealed</p>
        <h2 class="section-heading">Dr. Mendeleev’s Vault Unlocked!</h2>
        <p class="clue-copy">
          Every digital barrier has been overridden in sequence. Your team navigated atomic history, element classifications, quantum blocks, periodic radius trends, octet ion formation, and superheavy predictions.
        </p>
      </div>

      <div class="telemetry-grid">
        <div class="telemetry-cell">
          <span class="telemetry-label">Completion Time</span>
          <span class="telemetry-value accent-mint">${formatTime(appState.elapsedSeconds)}</span>
        </div>
        <div class="telemetry-cell">
          <span class="telemetry-label">Total Verification Attempts</span>
          <span class="telemetry-value accent-sky">${appState.attempts}</span>
        </div>
        <div class="telemetry-cell">
          <span class="telemetry-label">Hints Inspected</span>
          <span class="telemetry-value accent-brass">${appState.hintsUsed}</span>
        </div>
      </div>

      <div class="ptable-scroll-wrap">
        <table class="data-table">
          <thead>
            <tr>
              <th>Vault Stage</th>
              <th>Concept Domain</th>
              <th class="num">Master Code</th>
            </tr>
          </thead>
          <tbody>${rows}</tbody>
        </table>
      </div>

      <div class="btn-row">
        <button type="button" class="btn btn-primary" onclick="exportDebrief()">Export Escape Debrief (.txt)</button>
        <button type="button" class="btn btn-secondary" onclick="selectLock(1)">Review Locks 01–06</button>
      </div>
    </div>
  `;
}

function exportDebrief() {
  const lines = [
    `DR. MENDELEEV'S LOCKED PERIODIC VAULT — ESCAPE DEBRIEF`,
    `======================================================`,
    `Completion Time: ${formatTime(appState.elapsedSeconds)}`,
    `Verification Attempts: ${appState.attempts}`,
    `Hints Inspected: ${appState.hintsUsed}`,
    ``,
    `CRACKED MASTER CODES:`
  ];
  for (let i = 0; i < LOCK_META.length; i++) {
    const m = LOCK_META[i];
    lines.push(`- Lock 0${m.id} (${m.title}): ${m.codeDisplay}`);
  }
  const content = lines.join(`\n`);
  if (window.notebookAppApi && typeof window.notebookAppApi.triggerFileDownload === `function`) {
    window.notebookAppApi.triggerFileDownload({
      content: content,
      contentType: `text/plain`,
      encoding: `UTF-8`,
      filename: `mendeleev_vault_debrief.txt`
    });
  }
}

function handleResetVault(btn) {
  if (!btn) return;
  if (btn.dataset.armed !== `true`) {
    btn.dataset.armed = `true`;
    btn.classList.add(`btn-danger-armed`);
    btn.textContent = `Confirm Reset?`;
    setTimeout(function () {
      if (btn && btn.dataset.armed === `true`) {
        btn.dataset.armed = `false`;
        btn.classList.remove(`btn-danger-armed`);
        btn.textContent = `Reset Vault`;
      }
    }, 4000);
    return;
  }
  btn.dataset.armed = `false`;
  btn.classList.remove(`btn-danger-armed`);
  btn.textContent = `Reset Vault`;
  appState = createDefaultState();
  renderAll();
  saveState();
}

function renderAll() {
  updateTelemetry();
  renderStepper();
  renderActiveTerminal();
  renderPeriodicTable();
  renderInspector();
  renderLogbook();
}

async function initApp() {
  try {
    if (window.notebookAppApi && typeof window.notebookAppApi.getAppState === `function`) {
      const saved = await window.notebookAppApi.getAppState();
      if (saved && typeof saved === `object`) {
        const def = createDefaultState();
        appState = Object.assign({}, def, saved);
        appState.l1 = Object.assign({}, def.l1, saved.l1 || {});
        appState.l2 = Object.assign({}, def.l2, saved.l2 || {});
        appState.l3 = Object.assign({}, def.l3, saved.l3 || {});
        appState.l4 = Object.assign({}, def.l4, saved.l4 || {});
        appState.l5 = Object.assign({}, def.l5, saved.l5 || {});
        appState.l6 = Object.assign({}, def.l6, saved.l6 || {});
        if (!Array.isArray(appState.l6.ieOrder)) appState.l6.ieOrder = [];
        if (!Array.isArray(appState.solvedLocks)) appState.solvedLocks = [];
      }
    }
  } catch (e) {
    // Use default state on error
  }

  renderAll();
  startTimer();

  if (window.notebookAppApi && typeof window.notebookAppApi.notifyAppReady === `function`) {
    window.notebookAppApi.notifyAppReady();
  }
}

document.addEventListener(`DOMContentLoaded`, initApp);
</script>
</body>
</html>
