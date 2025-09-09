# CLAUDE.md - quickbuf-runtime Module

This file provides guidance to Claude Code when working with the QuickBuffers runtime library.

## Module Overview

The runtime provides the core infrastructure for QuickBuffers messages, including serialization, memory management, and JSON support. It's designed for zero-allocation operation in steady state with aggressive performance optimizations.

## Core Architecture

### Message Infrastructure
- `ProtoMessage.java` - Base interface for all generated messages with serialization, equality, and lifecycle methods
- `MessageFactory.java` - Factory interface for message instantiation
- `ProtoEnum.java` - Base interface for generated enum types
- `WireFormat.java` - Protocol buffers wire format constants and utilities

### Serialization Layer
- `ProtoSource.java` - Abstract input for reading protobuf binary data with optimized implementations for arrays, ByteBuffers, and streams
- `ProtoSink.java` - Abstract output for writing protobuf binary data with memory-efficient buffering
- `ArraySource.java`/`ArraySink.java` - Optimized implementations for byte arrays
- Direct memory variants available when `sun.misc.Unsafe` is accessible

### Memory Management Strategy
- **Pre-allocation**: All nested message fields are `final` and allocated at construction
- **Reusable Collections**: `RepeatedField` types grow but never shrink, avoiding allocation churn  
- **Mutable Everything**: All state is mutable to enable object reuse
- **Clear Operations**: `clearQuick()` resets state without deallocating backing storage

### JSON Support
- `JsonSink.java` - High-performance JSON serialization compliant with proto3 JSON mapping
- `JsonSource.java` - Basic JSON deserialization (optimized for common cases)
- `JsonEncoding.java`/`JsonDecoding.java` - Low-level JSON processing utilities
- `Base64.java` - Optimized Base64 encoding for bytes fields

## Key Classes and Patterns

### Collection Types
- `RepeatedMessage<T>` - Type-safe collections for message types with `next()` method for allocation-free addition
- `RepeatedFloat`, `RepeatedInt32`, etc. - Primitive collections backed by arrays
- `RepeatedString` - String collections with UTF-8 optimization
- `RepeatedBytes` - Bytes field collections

### String Handling
- `Utf8String.java` - Lazy UTF-8 string with byte-level operations
- `Utf8.java` - Optimized UTF-8 encoding/decoding utilities
- `Utf8Decoder.java` - Pluggable decoder interface for custom string handling (e.g., interning)

### Performance Optimizations
- `UnsafeAccess.java` - Conditional access to `sun.misc.Unsafe` for direct memory operations
- `ByteUtil.java` - Optimized byte manipulation utilities
- `Schubfach.java` - Fast double-to-string conversion for JSON
- `JdkMethods.java` - JDK version-specific optimizations

### Error Handling
- `InvalidProtocolBufferException.java` - Standard protobuf parsing errors
- `InvalidJsonException.java` - JSON parsing errors  
- `UninitializedMessageException.java` - Missing required field errors

## Development Patterns

### Adding New Field Types
1. **Create Collection Type**: Extend `RepeatedField` if needed
2. **Update ProtoSink/Source**: Add read/write methods for wire format
3. **Update JsonSink/Source**: Add JSON serialization support
4. **Generator Integration**: Update `FieldGenerator` to emit appropriate code

### Memory-Safe Operations
- Always check `has` bits before accessing optional fields
- Use `getMutable*()` methods to modify nested objects
- Call `clearQuick()` rather than creating new instances
- Prefer `copyFrom()` over field-by-field copying

### Performance Considerations
- Batch operations use `reserve()` to pre-size collections
- JSON operations bypass string allocation where possible
- Binary I/O uses direct buffer access when available
- Size calculation is cached and only recomputed on modification

## Testing Strategy

### Test Organization
- `ProtoTests.java` - Core message functionality and edge cases
- `ProtoFailTests.java` - Error handling and malformed input
- `JsonSourceTest.java` - JSON parsing correctness
- `CompatibilityTest.java` - Cross-version compatibility
- `UnsafeTest.java` - Direct memory access functionality

### Performance Testing
Generated messages include equals/hashCode implementations that are tested against reference implementations. The runtime includes extensive microbenchmarks for serialization paths.

### Integration Testing
Tests use generated messages from proto definitions in `src/test/resources/protos/`. These cover all supported field types and edge cases.

## Platform Considerations

### JDK Compatibility
- Supports Java 6+ with conditional features for newer JDKs
- `JdkMethods.java` handles version-specific optimizations
- GraalVM native-image support without configuration

### Android Support
- No reflection usage ensures R8/ProGuard compatibility
- Lightweight implementation suitable for mobile constraints
- Optional Unsafe usage degrades gracefully when unavailable

### Memory Model
- Thread-safe reads of immutable state
- Requires external synchronization for mutation
- No volatile fields to avoid memory barriers in hot paths