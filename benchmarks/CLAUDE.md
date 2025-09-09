# CLAUDE.md - benchmarks Module

This file provides guidance to Claude Code when working with the QuickBuffers benchmark module.

## Module Overview

This module contains JMH (Java Microbenchmark Harness) performance tests that compare QuickBuffers against other serialization libraries including protobuf-java, FlatBuffers, and various JSON implementations. The benchmarks validate QuickBuffers' performance claims and track regressions.

## Architecture

### Benchmark Categories
The benchmarks are organized into several categories:

- **encoding/**: Binary serialization performance tests
- **json/**: JSON serialization and parsing benchmarks  
- **comparison/**: Head-to-head comparisons with other libraries
- **wrapper/**: Primitive wrapper vs direct field access tests
- **jdk/**: JDK version-specific performance comparisons
- **flatbuffers/**: Comparisons with Google FlatBuffers

### Test Data Generation
Benchmarks use both synthetic and realistic data patterns:
- Small, medium, and large message sizes
- Nested message hierarchies
- Different field density patterns (sparse vs dense)
- Repeated field performance with various sizes

### Measurement Approach
- **JMH Framework**: Industry-standard microbenchmarking with proper warmup and statistical analysis
- **Multiple Metrics**: Throughput, latency, allocation rate, and memory footprint
- **Cross-Implementation**: Same test data used across different serialization libraries
- **JOL Integration**: Java Object Layout analysis for memory efficiency validation

## Key Benchmark Classes

### Core Performance Tests
- `EncodingBenchmark` - Binary serialization speed across message types
- `JsonEncodingBenchmark` - JSON serialization performance  
- `JsonParsingBenchmark` - JSON deserialization performance
- `AllocationBenchmark` - Memory allocation tracking in steady state

### Comparative Analysis
- `ProtobufComparison` - Direct comparison with protobuf-java and protobuf-javalite
- `FlatBuffersComparison` - Comparison with Google FlatBuffers for specific use cases
- `JsonLibraryComparison` - Jackson vs GSON vs built-in JSON performance

### Memory Analysis
- `PrintMemoryLayout` - JOL-based analysis of generated message memory layout
- `UnsafeUtil` - Direct memory access performance validation

## Development Workflow

### Running Benchmarks
```bash
# Build benchmark executable
mvn clean package -pl benchmarks -am

# Run all benchmarks
java -jar benchmarks/target/benchmarks.jar

# Run specific benchmark pattern
java -jar benchmarks/target/benchmarks.jar ".*Encoding.*"

# Quick development testing (shorter duration)
java -jar benchmarks/target/benchmarks.jar -f 1 -wi 2 -i 3
```

### Adding New Benchmarks
1. **Create Benchmark Class**: Use JMH annotations (@Benchmark, @Setup, @TearDown)
2. **Generate Test Data**: Use realistic message patterns in @Setup methods
3. **Measure Appropriately**: Choose correct JMH measurement modes (Throughput vs AverageTime)
4. **Compare Implementations**: Include relevant baseline implementations
5. **Document Results**: Add performance characteristics to benchmark documentation

### Benchmark Parameters
Use JMH `@Param` annotations to test across different conditions:
- Message sizes (small/medium/large)
- Data patterns (sparse/dense fields)  
- Implementation variants (eager/lazy allocation)
- JVM configurations (different heap sizes, GC algorithms)

## Performance Testing Strategy

### Baseline Establishment
Each benchmark includes baseline measurements against:
- **protobuf-java**: Standard Google implementation
- **protobuf-javalite**: Android-optimized version  
- **Jackson/GSON**: For JSON performance comparisons
- **Raw Java**: For theoretical performance limits

### Regression Detection
Benchmarks track performance across:
- Code generation changes
- Runtime optimizations
- JDK version upgrades
- Dependency updates

### Statistical Significance
JMH configuration ensures reliable results:
- Sufficient warmup iterations to reach steady state
- Multiple measurement iterations for statistical confidence
- Fork isolation to prevent JIT compiler interference
- Blackhole usage to prevent dead code elimination

## Interpretation Guidelines

### Understanding Results
- **Throughput**: Operations per second (higher is better)
- **Average Time**: Time per operation (lower is better) 
- **Allocation Rate**: Bytes allocated per operation (lower is better for QuickBuffers)
- **Memory Layout**: Object overhead and field packing efficiency

### Performance Characteristics
QuickBuffers typically shows:
- **Higher throughput** for repeated serialization of similar message types
- **Lower allocation rates** due to object reuse
- **Competitive parsing speed** with better allocation behavior
- **Smaller code size** compared to protobuf-java

### Benchmark Limitations
- Microbenchmarks may not reflect real-world usage patterns
- JIT compiler optimizations can vary between isolated tests and production
- Memory allocation benefits are most pronounced in high-frequency scenarios
- Results can vary significantly across JVM implementations and versions

## CI/CD Integration

### Automated Performance Testing
While full benchmark suites are too slow for regular CI, selected benchmarks run:
- On performance-critical pull requests
- During release candidate validation  
- On scheduled builds to track performance trends

### Performance Regression Detection
Long-term performance tracking helps identify:
- Code changes that impact performance
- JDK upgrades that affect benchmark results
- Dependency updates that change performance characteristics