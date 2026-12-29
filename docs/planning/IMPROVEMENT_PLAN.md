# Deepnote Monorepo Improvement Plan

This document outlines the remaining improvements identified during the codebase evaluation. Items already completed are marked as such.

## Completed Items ✅ (verified shipped)

### ~~Type Safety~~ (done, a36abd9)

- [x] Fixed Zod import syntax (`import { z } from 'zod'`)
- [x] Created typed Zod schemas for all block metadata (`block-metadata-schemas.ts`)
- [x] Added Zod validation for Jupyter notebook parsing
- [x] Replaced `z.any()` with typed schemas in `deepnote-file-schema.ts`

### ~~Error Handling~~ (done, 2ec8a9c)

- [x] Created `VisualizationBlockError` class with proper error messages
- [x] Created `ButtonBlockError` class for button validation errors
- [x] Changed from silent empty string returns to throwing descriptive errors

### ~~Input Validation~~ (done, 2ec8a9c)

- [x] Added `MAX_CUSTOM_DAYS = 36500` constant for date range limits
- [x] Added slider min/max bounds validation

### ~~Test Coverage~~ (done, 2ec8a9c)

- [x] Added tests for `code-blocks.ts`
- [x] Added tests for `sql-blocks.ts`
- [x] Added tests for `button-blocks.ts`
- [x] Added tests for `big-number-blocks.ts`
- [x] Added tests for `visualization-blocks.ts`
- [x] Added tests for `text-blocks.ts`

---

## ~~Phase 1: Validation Gaps~~ (done, a36abd9)

### ~~1.1 Date Validation~~ (done, a36abd9)

**File:** `packages/blocks/src/blocks/input-blocks.ts`

- [x] Added `isValidDate()` function to validate actual date validity (rejects `2024-02-30`, etc.)
- [x] Added `isValidDateRangeOrder()` function to validate date ranges (start <= end)
- [x] Updated `isValidAbsoluteDateRange()` to use both validations

### ~~1.2 Image URL Validation~~ (done, a36abd9)

**File:** `packages/blocks/src/blocks/image-blocks.ts`

- [x] Added `isValidImageUrl()` to validate URL format and protocols
- [x] Added `sanitizeImageUrl()` to sanitize invalid URLs
- [x] Created `ImageBlockError` class for error handling
- [x] Whitelisted protocols: http, https, data: (image types only)
- [x] Blocks javascript: protocol (XSS prevention)

### ~~1.3 Variable Name Collision Detection~~ (done, a36abd9)

**File:** `packages/blocks/src/blocks/python-utils.ts`

- [x] Added `PYTHON_KEYWORDS` set with all Python 3 reserved keywords
- [x] Added `PYTHON_BUILTINS` set with common built-in names
- [x] Added `isPythonKeyword()` and `isPythonBuiltin()` functions
- [x] Added `validatePythonVariableName()` for comprehensive validation with warnings

### ~~1.4 Deserialization Error Reporting~~ (done, a36abd9)

**File:** `packages/blocks/src/deserialize-file/deserialize-deepnote-file.ts`

- [x] Created `DeepnoteFileParseError` custom error class
- [x] Shows up to 5 validation issues with context
- [x] Includes block/notebook index hints for location
- [x] Provides `firstIssueMessage` getter for simple error handling

---

## Phase 2: Additional Test Coverage

### 2.1 Edge Cases

**Tasks:**

- [ ] Add tests for empty inputs across all block types (partially covered: `python-utils.test.ts`, `sql-blocks.test.ts`, `data-frame.test.ts` already include empty/malformed-input cases)
- [ ] Add tests for unicode/special character handling
- [ ] Add tests for maximum length inputs
- [ ] Add tests for malformed metadata

### 2.2 Integration Tests

**Tasks:**

- [ ] Add end-to-end tests for notebook conversion
- [ ] Add tests for round-trip conversions (Deepnote → Jupyter → Deepnote). Note: `@deepnote/convert` currently implements only Jupyter → Deepnote (`packages/convert/src/jupyter-to-deepnote.ts`); a Deepnote → Jupyter converter must exist before round-trip tests are possible.
- [ ] Add tests for real-world notebook files

### 2.3 Error Path Tests

**Tasks:**

- [ ] Add tests for all error conditions
- [ ] Add tests for validation failures
- [ ] Add tests for recovery from malformed data

---

## Phase 3: Code Quality & Architecture ✅

### ~~3.1 Type Improvements~~ (done, 6410fc4)

**Tasks:**

- [x] Audited remaining uses of `as` type assertions
- [x] Replaced type assertion in text-blocks.ts with type guard (`isTodoTextBlock`)
- [x] Added branded types for IDs (BlockId, NotebookId, ProjectId, IntegrationId)
- [x] Created helper functions (`asBlockId`, `asNotebookId`, etc.) for type-safe ID creation

### ~~3.2 Code Organization~~ (done, 6410fc4)

**Tasks:**

- [x] Extracted validation logic into separate module (`validation/index.ts`)
- [x] Created standardized `ValidationResult` type and utilities
- [x] Created `ValidationError` base class for consistent error handling
- [x] Added type guards for all text block types

### 3.3 Performance

**Tasks:**

- [ ] Profile Zod schema validation performance (future)
- [ ] Consider lazy schema compilation if needed (future)
- [ ] Add benchmarks for critical paths (future)

---

## Phase 4: Documentation (partial)

### 4.1 API Documentation ✅

**Tasks:**

- ~~[x] Added JSDoc to `createPythonCode()` with full parameter descriptions and examples~~ (done, 32fe1d4)
- ~~[x] Added JSDoc to `createMarkdown()` with examples for different block types~~ (done, 32fe1d4)
- ~~[x] Added JSDoc to `stripMarkdown()` with usage examples~~ (done, 32fe1d4)
- [ ] Add JSDoc to remaining public exports (future)

### 4.2 Architecture Documentation

**Tasks:**

- [ ] Document the block system architecture (future)
- [ ] Document the conversion pipeline (future)
- [ ] Add diagrams for data flow (future)

### 4.3 Error Documentation

**Tasks:**

- [ ] Document all error types and their meanings (future)
- [ ] Add troubleshooting guide for common errors (future)
- [ ] Document validation rules (future)

---

## Phase 5: Future Enhancements

### 5.1 Extended Block Support

**Tasks:**

- [ ] Add support for additional block types as needed
- [ ] Consider plugin architecture for custom blocks

### 5.2 Validation Framework

**Tasks:**

- [ ] Consider creating a unified validation framework
- [ ] Add configurable validation levels (strict, lenient)
- [ ] Add validation result reporting

### 5.3 Developer Experience

**Tasks:**

- [ ] Add debug mode with verbose logging
- [ ] Add schema visualization tools
- [ ] Consider adding a CLI for validation

---

## Implementation Priority

1. **High Priority:** Phase 1 (Validation Gaps) - Security and correctness
2. **Medium Priority:** Phase 2 (Test Coverage) - Reliability
3. **Medium Priority:** Phase 3 (Code Quality) - Maintainability
4. **Lower Priority:** Phase 4 (Documentation) - Usability
5. **Future:** Phase 5 (Enhancements) - Features

## Notes

- Always run `pnpm test`, `pnpm typecheck`, and `pnpm biome:check` before committing
- Follow existing code patterns in the repository
- Add tests for any new functionality
- Update this document as items are completed
