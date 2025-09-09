# CLAUDE.md - quickbuf-compat Module

This file provides guidance to Claude Code when working with the QuickBuffers compatibility module.

## Module Overview

This module provides alternative JSON serialization implementations based on popular JSON libraries (Jackson and GSON). It serves as an adapter layer between QuickBuffers messages and existing JSON processing infrastructure.

## Architecture

### Library Integration
The module provides drop-in replacements for the built-in `JsonSink` and `JsonSource` classes:

- `JacksonSink.java`/`JacksonSource.java` - Jackson Core integration for streaming JSON
- `GsonSink.java`/`GsonSource.java` - Google GSON integration

### Dependency Strategy
All JSON library dependencies are marked as `provided` scope, allowing applications to choose their preferred JSON library version without creating conflicts.

## Implementation Patterns

### Jackson Integration
- **JacksonSink**: Wraps Jackson's `JsonGenerator` for streaming output
- **JacksonSource**: Wraps Jackson's `JsonParser` for streaming input
- Preserves Jackson's streaming performance characteristics
- Supports all Jackson configuration options (pretty printing, field naming, etc.)

### GSON Integration  
- **GsonSink**: Adapts GSON's `JsonWriter` for QuickBuffers output
- **GsonSource**: Adapts GSON's `JsonReader` for QuickBuffers input
- Maintains GSON's configuration and customization capabilities
- Handles GSON's string-based number handling appropriately

## Development Guidelines

### Adding New JSON Library Support
1. **Create Sink/Source Pair**: Implement both input and output adapters
2. **Handle Library Quirks**: Each JSON library has different number handling, string encoding, and streaming characteristics
3. **Maintain Proto3 Compliance**: Ensure the adapter preserves proto3 JSON mapping semantics
4. **Test with Generated Messages**: Verify compatibility with all field types and edge cases
5. **Document Dependencies**: Add appropriate `provided` dependencies to pom.xml

### Error Handling
- Translate library-specific exceptions to `InvalidJsonException` where appropriate
- Preserve error context and position information when available
- Handle malformed input gracefully

### Performance Considerations
- Minimize object allocation in hot paths
- Leverage library-specific optimizations (e.g., Jackson's streaming API)
- Avoid unnecessary string conversions
- Consider buffer sizing for optimal throughput

## Usage Patterns

### Typical Integration
Applications using this module typically:
1. Include the specific JSON library dependency in their project
2. Replace built-in JSON sinks/sources with compat versions
3. Configure the underlying JSON library as needed
4. Use identical QuickBuffers serialization patterns

### Library Selection Guidelines
- **Jackson**: Best for high-performance streaming scenarios and complex configuration needs
- **GSON**: Good for simple use cases and legacy codebases already using GSON
- **Built-in**: Optimal for new code that doesn't require specific JSON library features

## Testing Strategy

### Library-Specific Tests
Tests verify that each adapter properly handles:
- All protobuf field types (primitives, messages, repeated, oneof)
- Proto3 JSON mapping compliance (field naming, default values, etc.)
- Error conditions and malformed input
- Round-trip serialization/deserialization

### Cross-Library Compatibility
Tests ensure that JSON produced by one library can be consumed by another, maintaining portability across different JSON processing environments.

## Limitations

### Library Version Compatibility
The module targets stable APIs of the supported JSON libraries. Breaking changes in major library versions may require adapter updates.

### Feature Coverage
Not all advanced features of each JSON library are exposed through the adapter interface. Complex customizations may require direct library usage alongside QuickBuffers.

### Performance Trade-offs
While these adapters maintain good performance, the built-in JSON implementation is specifically optimized for QuickBuffers and may be faster for applications that don't require specific library features.