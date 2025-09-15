# Step 1: Basic Data Model - Design Decisions

## Overview
Created a comprehensive data warehouse model combining relational and measurement data for an electrical monitoring system processing 10,000 inserts per second.

## Table Design Decisions

### Dimension Tables
All dimension tables follow a consistent pattern with:
- **Surrogate Keys**: Integer primary keys for data warehouse performance
- **Source IDs**: Original system identifiers for traceability
- **Type 2 SCD Fields**: effective_date, expiry_date, is_current for historical tracking
- **Business Keys**: Natural keys from source systems

### Fact Table (SensorMeasurements)
- **High-Volume Design**: Optimized for 10,000 inserts/second
- **Partitioning Keys**: year, month, day, hour for time-based partitioning
- **Denormalized Structure**: Includes phase directly to avoid joins during queries
- **Bigint ID**: Surrogate key to handle high volume

### Key Design Rationale

#### 1. Surrogate Keys vs Natural Keys
**Choice**: Surrogate keys for all tables
**Rationale**: 
- Better performance for joins and indexes
- Insulates warehouse from source system changes
- Enables Type 2 SCD implementation
- Consistent integer keys across all tables

#### 2. Type 2 SCD Implementation
**Choice**: Implemented for all dimension tables
**Rationale**:
- Required for historical tracking of configuration changes
- Enables point-in-time analysis
- Supports audit requirements
- Allows for phase assignment corrections

#### 3. Denormalized Fact Table
**Choice**: Include phase directly in SensorMeasurements
**Rationale**:
- Reduces join complexity for high-volume queries
- Improves query performance for 10k inserts/second
- Simplifies partitioning strategy
- Aligns with measurement model requirements

#### 4. Partitioning Strategy
**Choice**: Time-based partitioning on year/month/day/hour
**Rationale**:
- Natural partition key for time-series data
- Enables efficient data pruning and archiving
- Supports parallel processing
- Optimizes for both inserts and queries

## Alternative Approaches Considered

### 1. Normalized Fact Table
**Alternative**: Separate phase dimension table
**Rejected Because**:
- Additional joins would impact 10k inserts/second performance
- Phase is relatively static (A, B, C only)
- Denormalization acceptable for this use case

### 2. Natural Keys Only
**Alternative**: Use source system IDs as primary keys
**Rejected Because**:
- Poor performance for large-scale data warehouse
- Difficult to implement Type 2 SCD
- Fragile to source system changes

### 3. No Historical Tracking
**Alternative**: Only current state dimensions
**Rejected Because**:
- Requirement for historical phase change tracking
- Audit and compliance needs
- Business requirement for point-in-time analysis

## Performance Considerations

### Insert Performance
- Partitioned fact table enables parallel inserts
- Surrogate keys reduce index maintenance overhead
- Denormalized structure minimizes join operations

### Query Performance
- Time-based partitioning enables partition pruning
- Surrogate keys provide efficient join performance
- Type 2 SCD fields enable current state filtering

### Storage Optimization
- Partitioning enables data lifecycle management
- Type 2 SCD allows archiving of historical data
- Efficient data types chosen for all fields

## Trade-offs Made

### Storage vs Performance
- **Trade-off**: Additional storage for Type 2 SCD fields
- **Benefit**: Historical tracking and audit capabilities
- **Justification**: Storage cost acceptable for business value

### Normalization vs Denormalization
- **Trade-off**: Denormalized phase in fact table
- **Benefit**: Improved insert and query performance
- **Justification**: Phase is low-cardinality, stable attribute

### Complexity vs Functionality
- **Trade-off**: More complex schema with SCD fields
- **Benefit**: Full historical tracking capabilities
- **Justification**: Required for business requirements
