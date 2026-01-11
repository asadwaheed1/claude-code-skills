---
name: android-to-flutter-analyzer
description: |
  This skill analyzes Flutter code generated from Android source to verify if it's an accurate clone and identify differences from the original logic and structure.
  It should be used when users need to validate the quality and accuracy of their Android to Flutter conversion, ensuring functional parity and structural integrity.
---

# Android to Flutter Analyzer

This skill analyzes Flutter code generated from Android source to verify if it's an accurate clone and identify differences from the original logic and structure.

## Overview

The analyzer evaluates converted Flutter applications against their Android counterparts, checking for:
- Functional parity between Android and Flutter implementations
- Structural similarity in app architecture
- Missing or altered business logic
- UI/UX fidelity compared to the original
- Platform-specific feature implementation accuracy

## Before Implementation

Gather context to ensure accurate analysis:

| Source | Gather |
|--------|--------|
| **Original Codebase** | Complete Android source code, project structure, dependencies, and architecture patterns |
| **Converted Codebase** | Flutter code generated from the Android source |
| **Conversation** | User's specific requirements, constraints, and acceptance criteria |
| **Skill References** | Analysis patterns from `references/` (comparison heuristics, quality metrics) |
| **User Guidelines** | Acceptance criteria for functional parity, critical features to verify |

Ensure all required context is gathered before implementing.
Only ask user for THEIR specific requirements (domain expertise is in this skill).

## Analysis Criteria

### 1. Functional Parity Assessment
- Compare core features and functionality between Android and Flutter versions
- Verify business logic implementation matches the original
- Check that user flows remain consistent
- Validate data handling and storage patterns

### 2. Structural Similarity Check
- Analyze app architecture patterns
- Compare module organization and separation of concerns
- Verify navigation flow similarity
- Assess state management approach alignment

### 3. UI/UX Fidelity Verification
- Compare screen layouts and component arrangements
- Verify visual elements match the original design
- Check responsive behavior across different screen sizes
- Validate interactive elements and their behaviors

### 4. Platform-Specific Implementation Accuracy
- Confirm proper use of Flutter widgets equivalent to Android views
- Verify platform-specific feature implementations
- Check proper usage of Flutter plugins for Android services
- Assess performance characteristics

## Analysis Process

### 1. Code Structure Analysis
- Compare project folder structures
- Verify class/module equivalency mapping
- Identify missing or additional components
- Assess overall architecture similarity

### 2. Feature Mapping Verification
- Create feature comparison matrix
- Identify Android-specific features that need Flutter equivalents
- Flag any missing functionality
- Highlight newly introduced features

### 3. Business Logic Integrity Check
- Compare algorithm implementations
- Verify data processing logic matches
- Check API call patterns and parameters
- Validate error handling approaches

### 4. User Interface Comparison
- Map Android layouts to Flutter widgets
- Verify UI component equivalency
- Check for visual regression issues
- Assess accessibility feature implementation

## Analysis Output Format

The analyzer produces a comprehensive report with:

### 1. Similarity Score
- Overall percentage match between Android and Flutter codebases
- Categorized scores for different aspects (UI, logic, structure, etc.)

### 2. Detailed Differences Report
- List of features with status (identical, modified, missing, added)
- Code snippets showing differences
- Recommendations for addressing gaps

### 3. Risk Assessment
- Critical differences that may affect functionality
- Potential areas for user experience deviation
- Performance implications of conversion

### 4. Action Items
- Specific tasks to achieve higher fidelity
- Recommended improvements for better parity
- Priority ranking for addressing differences

## Quality Metrics

### Functional Completeness (Weight: 35%)
- Percentage of Android features implemented in Flutter
- Correctness of business logic translation
- Data flow integrity maintenance

### Structural Fidelity (Weight: 25%)
- Preservation of app architecture patterns
- Module organization similarity
- Dependency relationship maintenance

### UI/UX Consistency (Weight: 25%)
- Visual appearance similarity
- Interaction pattern consistency
- Responsive behavior equivalence

### Platform Adherence (Weight: 15%)
- Proper use of Flutter best practices
- Efficient resource utilization
- Performance optimization alignment

## Analysis Checklist

When performing analysis, verify:

- [ ] All major Android activities have Flutter equivalents
- [ ] Core business logic remains unchanged
- [ ] Data models and persistence are properly converted
- [ ] Network calls and API interactions are equivalent
- [ ] Navigation patterns match the original flow
- [ ] UI components correspond to original designs
- [ ] Platform-specific features are properly handled
- [ ] Error handling mechanisms are preserved
- [ ] Performance characteristics are maintained
- [ ] Security implementations are equivalent

## Common Issues to Identify

### 1. Logic Discrepancies
- Algorithm differences between implementations
- Data processing variations
- Conditional logic changes

### 2. Structural Deviations
- Changed app architecture patterns
- Altered module dependencies
- Modified component relationships

### 3. UI/UX Divergences
- Visual appearance differences
- Interaction behavior changes
- Responsive design inconsistencies

### 4. Feature Gaps
- Missing functionality from original
- Altered user workflows
- Removed capabilities

## Remediation Recommendations

Based on analysis findings, provide:

- Specific code changes to improve parity
- Architecture adjustments for better alignment
- UI/UX modifications for enhanced fidelity
- Performance optimizations for better experience