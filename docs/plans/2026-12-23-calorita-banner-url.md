# Calorita Banner URL Implementation Plan

> **For Claude:** REQUIRED SUB-SKILL: Use superpowers:executing-plans to implement this plan task-by-task.

**Goal:** Send the floating Calorita banner CTA to `https://calorita.app/`.

**Architecture:** Replace the locale-dependent Google Play target with a fixed destination string and bind the CTA directly to that string. Preserve locale selection, banner content, and RickAndMortyDle site URLs.

**Tech Stack:** Angular 20, TypeScript, Angular template compiler, npm.

---

### Task 1: Update the floating banner destination

**Files:**
- Modify: `Quizverse.Frontend/src/app/components/floating-banner/floating-banner.ts`
- Modify: `Quizverse.Frontend/src/app/components/floating-banner/floating-banner.html`

**Steps:**
1. Change `targetUrl` from a computed value to the literal `https://calorita.app/`.
2. Update the CTA binding to read the string property.
3. Run `npm run build` from `Quizverse.Frontend`; expect a successful Angular production build.
4. Confirm built output contains `https://calorita.app/` as the banner destination.
5. Commit the implementation and plan.
