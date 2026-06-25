# 🚀 [Project Name]

[![CI](https://github.com/[username]/[repo]/actions/workflows/ci.yml/badge.svg)](https://github.com/[username]/[repo]/actions)
[![Coverage](https://img.shields.io/badge/coverage-82%25-green)](https://github.com/[username]/[repo])
[![Lighthouse](https://img.shields.io/badge/lighthouse-95%25-blue)](https://pagespeed.web.dev/)
[![TypeScript](https://img.shields.io/badge/TS-Strict-3178C6)](https://www.typescriptlang.org/)

## 🎯 Overview
Краткое описание проекта и бизнес-ценности. Пример: *"Полноценный e-commerce каталог с domain-driven архитектурой, SSR-совместимым стейтом и полным CI/CD циклом."*

## 🛠 Tech Stack
| Layer | Tools |
|-------|-------|
| **Core** | Vue 3.5.38 (`<script setup>`), TypeScript 6.0.2 (`strict`) |
| **State & Routing** | Pinia 3.0.4 (setup stores), Vue Router 5.1.0 |
| **Build & DevEx** | Vite 8.1.0, ESLint + `@typescript-eslint`, Prettier |
| **Testing** |  |
| **Quality & CI** | GitHub Actions |
| **Deploy** | GitHub Pages |

## 📦 Key Features
- ✅ Domain-separated state (Pinia + FSD)
- ✅ Lazy-loaded routes + navigation guards + scroll behavior
- ✅ API contracts via OpenAPI + runtime validation (Valibot/Zod)
- ✅ Full E2E coverage for critical user flows
- ✅ Performance budgets & zero-`any` policy

## 🏗 Architecture
Проект следует **Feature-Sliced Design (FSD)**:

src/

├── app/ # Инициализация, провайдеры, роутер

├── assets/ # Картинки

├── components/ # Маршруты (композиция виджетов)

└── store/ # Хранилище Pinia

📌 *Импорт-правила:* Валидируются `eslint-plugin-boundaries`. Обратные и cross-imports запрещены.

## 📊 Metrics & CI/CD
| Метрика | Значение | Инструмент |
|---------|----------|------------|
| **Lighthouse Performance** | `95` | `@lhci/cli` |
| **Accessibility** | `100` | `@lhci/cli` + `axe-core` |
| **Test Coverage** | `82%` (critical paths) | `vitest --coverage` |
| **Initial Bundle** | `142 KB` (gzip) | `rollup-plugin-visualizer` |
| **CI Duration** | `~4 min` | GitHub Actions |

## 🚀 Getting Started
```bash
npm install
npm run dev

pnpm typecheck && pnpm lint
pnpm test:unit
pnpm test:e2e


# Vue 3 + TypeScript + Vite + Pinia + Vue Router + ESLint + tailwindCSS + Sass

This template should help get you started developing with Vue 3 and TypeScript in Vite. The template uses Vue 3 `<script setup>` SFCs, check out the [script setup docs](https://v3.vuejs.org/api/sfc-script-setup.html#sfc-script-setup) to learn more.

Learn more about the recommended Project Setup and IDE Support in the [Vue Docs TypeScript Guide](https://vuejs.org/guide/typescript/overview.html#project-setup).
