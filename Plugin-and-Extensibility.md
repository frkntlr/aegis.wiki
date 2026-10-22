# Aegis Plugin Architecture & Community Extensibility

## Living Memory (Three Bullets)
• Modular `LanguageExtractor` interface supporting TypeScript, Python, GDScript, Rust, Go, and C#.
• Extensible `IdeAdapter` interface for adding custom developer editors with automated isolation.
• Zero-token RFC triage workflow (`aegis rfc:triage`) converting community proposals into actionable issues.

## 🧩 Plugin & Extensibility Specification

### 1. Language Extractor Plugins
Adding support for a new programming language requires implementing the standard `LanguageExtractor` interface:
```typescript
export interface LanguageExtractor {
  canHandle(filePath: string): boolean;
  extractSkeleton(source: string, filePath: string): ExtractedSkeleton;
}
```
Community extractors register via `ExtractorRegistry.register(new MyLanguageExtractor())` with zero modifications to core dispatcher code.

### 2. Community RFC Workflow
Community members submit proposals via GitHub Discussions. Running `aegis rfc:triage "<Title>" "<Body>"` parses target files, derives acceptance criteria, creates a NotebookLM research note, and prepares GitHub Issues automatically.

_Published to Aegis Living Memory on: 2026-10-22T20:18:18.574Z_