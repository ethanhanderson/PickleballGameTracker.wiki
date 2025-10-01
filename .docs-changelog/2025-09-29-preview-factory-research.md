# Documentation Update: Preview Data Factory Research

**Date**: 2025-09-29  
**Type**: Technical research and specification  
**Affected areas**: Preview system, test data generation, factory patterns

## Summary

Comprehensive technical research and documentation for a suite of preview data factories to replace static hardcoded test data. Created detailed specifications for 5 factories with implementation requirements, API contracts, validation rules, and rollout plans.

## Documents Created

### 1. Factory Technical Specifications

#### Core Factories (v1.2 - High Priority)

**Active Game Factory** (`systems/runtime/factory-active-game.md`)

- **Purpose**: Generate in-progress games with flexible scores and states
- **Key Features**: Score configuration, game state control, server configuration, rally estimation
- **Benefits**: Replaces 11 static game instances, enables flexible testing scenarios
- **API**: 15+ configuration methods, 6 convenience presets
- **Performance**: <0.1ms per game, <10ms for batch of 100

**Player Profile Factory** (`systems/data/factory-player-profile.md`)

- **Purpose**: Generate diverse player rosters with realistic distributions
- **Key Features**: 100+ unique names, skill distribution, handedness ratio, batch generation
- **Benefits**: Enables roster sizes from 4-100+, realistic search testing, performance testing
- **API**: Name pools, skill distributions, roster size presets
- **Performance**: <2ms for realistic roster (12 players)

**Team Profile Factory** (`systems/data/factory-team-profile.md`)

- **Purpose**: Generate teams with automatic player pairing
- **Key Features**: Multiple pairing strategies, name generation, relationship integrity
- **Benefits**: Automatic team creation from player pools, skill-balanced pairings
- **API**: Pairing algorithms (sequential, skill-matched, balanced)
- **Dependencies**: Requires PlayerProfileFactory
- **Performance**: <5ms for 12 players + 6 teams

#### Extended Factories (v1.3 - Medium Priority)

**Game Variation Factory** (`systems/data/factory-game-variation.md`)

- **Purpose**: Generate game variations with rule validation
- **Key Features**: Rule validation, matchup-specific generations, catalog generation
- **Benefits**: Flexible variation creation, automatic validation, realistic catalogs
- **API**: Rule configuration, validation integration, catalog presets
- **Performance**: <1ms per variation, <50ms for catalog of 50

**Game Event Factory** (`systems/runtime/factory-game-event.md`)

- **Purpose**: Generate realistic event sequences with rally structure
- **Key Features**: Rally generation, narrative flow, realistic timing
- **Benefits**: Coherent game stories, replay testing, event-driven UI testing
- **API**: Rally sequences, narrative generation, timing algorithms
- **Performance**: <10ms for 20-minute game narrative

### 2. Factory Index and Overview

**Preview Data Factories Index** (`systems/runtime/preview-data-factories.md`)

- **Purpose**: Central index for all factory documentation
- **Contents**:
  - Factory catalog with status and links
  - Architecture pattern guidelines
  - Integration points (PreviewEnvironment, PreviewDataSeeder, tests)
  - Realistic data guidelines (minimum, ideal, performance sizes)
  - Distribution recommendations (skills, handedness, game types)
  - Rollout plan (v1.2 and v1.3)
  - Migration strategy
  - Performance benchmarks
  - Validation checklists

### 3. Index Updates

**Systems.md**

- Added link to `preview-data-factories` in Runtime section

**preview-environment.md**

- Added reference to factory specifications in References section

## Key Research Findings

### Model Constraints Documented

#### Game Model

- Score range: 0-21 (typically)
- Server validation: 1 or 2
- State machine: `.initial`, `.serving`, `.playing`, `.paused`, `.completed`
- Rally-score correlation requirements
- Elapsed time estimation formulas

#### PlayerProfile Model

- No explicit name length constraints (but typically 1-50 chars)
- Skill levels: 4 levels + unknown
- Handedness: 2 options + unknown
- Real-world distribution: 50% intermediate, 25% advanced, 15% beginner, 10% expert

#### TeamProfile Model

- Players via @Relationship (SwiftData)
- Team size computed from player count
- Relationship integrity requirements for ModelContext

#### GameVariation Model

- Validated constraints: winningScore (1-50), teamSize (1-6), timeLimit (60-7200s)
- Validation method: `validate()` and `createValidated()`
- 17 default variations defined

#### GameEvent Model

- 17 event types with specific semantics
- Timestamp relative to game start
- Team attribution logic
- Score snapshot capability

### Realistic Data Patterns

#### Minimum Viable Data (for basic functionality)

- Players: 4 minimum (for 2 teams)
- Teams: 2 minimum (for 1 match)
- Games: 3-5 (for list views)
- Variations: 5-10 (for catalog)

#### Ideal Data (for realistic testing)

- Players: 10-20 (varied skills, searchable)
- Teams: 5-10 (balanced pairings)
- Games: 15-30 (history scrolling)
- Variations: 15-20 (catalog browsing)

#### Performance Data (for stress testing)

- Players: 50-100+ (scroll performance)
- Teams: 25-50+ (team selection)
- Games: 100-500+ (pagination)
- Variations: 50-100+ (catalog filtering)

### Distribution Standards

Based on real-world pickleball demographics:

- **Skill**: 50% intermediate, 25% advanced, 15% beginner, 10% expert
- **Handedness**: 90% right, 10% left
- **Game Types**: 60% recreational, 20% training, 15% tournament, 5% social
- **Archive Ratios**: 90% active players, 85% active teams

### Performance Benchmarks

Target performance for all factories:

- Single generation: <0.5ms
- Batch of 10: <5ms
- Batch of 100: <50ms
- Batch of 1000: <500ms

Memory per instance:

- Player: ~1KB
- Team: ~2KB
- Game: ~3KB
- Variation: ~1KB

## Architecture Decisions

### Pattern Consistency

All factories follow `CompletedGameFactory` pattern:

1. Fluent Builder API with method chaining
2. Random realistic defaults
3. Explicit generation method
4. Batch generation support
5. Convenience presets for common scenarios
6. Comprehensive inline documentation

### Validation Strategy

- Model constraints enforced at factory level
- Use existing validation methods where available (`GameVariation.createValidated()`)
- Factory generates valid instances or throws clear errors
- Edge cases handled with sensible defaults

### Integration Approach

- Optional ModelContext for relationship integrity
- Coordination between factories (Player → Team → Game)
- PreviewEnvironment scenario integration
- Test fixture generation support

## Rollout Plan

### v1.2 (Q4 2025) - Foundation

**Deliverables**:

1. ActiveGameFactory implementation
2. PlayerProfileFactory implementation
3. TeamProfileFactory implementation
4. PreviewData migration
5. SwiftDataSeeding migration
6. Performance benchmarks
7. Unit test coverage

**Impact**: Replaces all static game/player/team data

### v1.3 (Q1 2026) - Extension

**Deliverables**:

1. GameVariationFactory implementation
2. GameEventFactory implementation
3. Catalog generation
4. Event narrative generation
5. Complete deprecation of static data

**Impact**: Full factory coverage for all preview data

## Migration Strategy

### Three-Phase Approach

**Phase 1: Deprecation**

- Mark static instances with deprecation warnings
- Link to factory equivalents

**Phase 2: Parallel Support**

- Keep old APIs wrapping new factories
- Allow gradual migration
- Monitor usage

**Phase 3: Removal**

- Remove deprecated code after 1-2 releases
- Full factory-based implementation

## Validation & Testing Requirements

### Per Factory

- [ ] Unit tests for all configuration methods
- [ ] Batch generation tests
- [ ] Preset validation tests
- [ ] Performance benchmark tests
- [ ] Edge case coverage

### Integration

- [ ] Factory combination tests (players → teams → games)
- [ ] ModelContext relationship integrity
- [ ] PreviewEnvironment integration
- [ ] Seeder functionality
- [ ] Preview rendering tests

## Benefits Summary

### Code Quality

- ✅ Eliminates code duplication
- ✅ Centralizes test data generation
- ✅ Enforces model constraints
- ✅ Improves maintainability

### Testing

- ✅ Enables specific scenario testing
- ✅ Supports performance testing with large data sets
- ✅ Provides realistic data distributions
- ✅ Facilitates search and filter testing

### Developer Experience

- ✅ Fluent, intuitive API
- ✅ Comprehensive documentation
- ✅ Preset scenarios for common cases
- ✅ Clear migration path

### Performance

- ✅ Fast generation (<1ms per instance)
- ✅ Efficient batch operations
- ✅ Low memory overhead
- ✅ Scalable to large data sets

## References

- **Factory Specs**:
  - `systems/runtime/factory-active-game.md`
  - `systems/data/factory-player-profile.md`
  - `systems/data/factory-team-profile.md`
  - `systems/data/factory-game-variation.md`
  - `systems/runtime/factory-game-event.md`
- **Index**: `systems/runtime/preview-data-factories.md`

- **Related**:

  - `systems/runtime/preview-environment.md` (updated)
  - `systems/ux/previews.md`
  - `Systems.md` (updated)

- **Pattern**: `Core/Support/Preview/CompletedGameFactory.swift` (existing v1.1)

## Next Steps

1. **Review & Feedback**: Team review of specifications
2. **Prioritization**: Confirm v1.2 scope and timeline
3. **Implementation**: Begin ActiveGameFactory (highest impact)
4. **Testing**: Establish benchmark suite
5. **Documentation**: Create implementation examples
6. **Migration**: Plan PreviewData refactoring

---

This research provides the foundation for systematic replacement of static preview data with flexible, maintainable factories that will improve testing capabilities and code quality across the project.
