# Step 3: Historical Phase Updates - Design Strategy

## Problem Statement
Circuit phase assignments can be corrected when the true electrical connection is discovered to be different (e.g., A → B → C). This affects:
- Historical sensor measurements
- Circuit configuration tracking  
- Data integrity and consistency

## Phase Change Strategy

### Approach: Complete Historical Update with Audit Trail

**Strategy**: When a phase assignment is corrected, update ALL historical records while maintaining a complete audit trail of the change.

### Implementation Details

#### 1. Phase Change Process
```sql
-- Step 1: Create audit record in PhaseChangeHistory
INSERT INTO PhaseChangeHistory (
    circuit_id, old_phase, new_phase, change_timestamp, change_reason
) VALUES (
    @circuit_id, 'A', 'B', GETDATE(), 'Electrical testing revealed true connection'
);

-- Step 2: Update all historical Circuit records
UPDATE Circuit 
SET phase = 'B' 
WHERE source_circuit_id = @source_circuit_id;

-- Step 3: Update all historical SensorMeasurements
UPDATE SensorMeasurements 
SET phase = 'B' 
WHERE sensor_id = @sensor_id AND phase = 'A';
```

#### 2. Data Model Updates
The data model already includes:
- `PhaseChangeHistory` table for audit trail
- Type 2 SCD in `Circuit` table for historical tracking
- Denormalized phase in `SensorMeasurements` for efficient updates

### Query Patterns

#### Current Phase Query
```sql
-- Get current phase assignment for a circuit
SELECT c.phase, c.is_active
FROM Circuit c
WHERE c.source_circuit_id = @circuit_id 
AND c.is_current = true;
```

#### Historical Phase Tracking
```sql
-- Get complete phase change history for a circuit
SELECT pch.old_phase, pch.new_phase, pch.change_timestamp, pch.change_reason
FROM PhaseChangeHistory pch
JOIN Circuit c ON pch.circuit_id = c.circuit_id
WHERE c.source_circuit_id = @circuit_id
ORDER BY pch.change_timestamp;
```

#### Point-in-Time Phase Query
```sql
-- Get phase assignment at a specific point in time
SELECT c.phase
FROM Circuit c
WHERE c.source_circuit_id = @circuit_id
AND c.effective_date <= @query_date
AND (c.expiry_date > @query_date OR c.expiry_date IS NULL);
```

## Trade-offs Analysis

### Data Consistency Implications

#### Pros:
- **Complete Consistency**: All historical data reflects corrected phase assignments
- **Accurate Analysis**: Historical voltage analysis uses correct phase information
- **Audit Trail**: Complete record of all phase changes maintained
- **Data Integrity**: No orphaned or inconsistent phase assignments

#### Cons:
- **Update Complexity**: Requires updating millions of historical records
- **Processing Time**: Large updates may take significant time
- **Concurrent Access**: Updates may impact real-time queries

### Storage Overhead

#### Pros:
- **Minimal Additional Storage**: Only PhaseChangeHistory table added
- **Efficient Structure**: Denormalized phase in fact table enables direct updates

#### Cons:
- **Audit Table Growth**: PhaseChangeHistory will grow over time
- **Partitioning Required**: Need partitioning strategy for audit table

### Query Complexity

#### Pros:
- **Simplified Queries**: No need to join multiple tables for phase information
- **Consistent Results**: All queries return consistent phase assignments
- **Performance**: Direct phase access in fact table

#### Cons:
- **Update Queries**: Complex update logic required
- **Validation**: Need to ensure update completeness

### Migration Complexity

#### Pros:
- **One-Time Process**: Phase corrections are infrequent events
- **Automated Process**: Can be scripted and automated
- **Rollback Capability**: Can be reversed if needed

#### Cons:
- **Large Updates**: May require batch processing for large datasets
- **Downtime**: May require maintenance windows for large corrections
- **Testing**: Requires thorough testing of update process

## Alternative Approaches Considered

### 1. View-Based Approach
**Alternative**: Create views that apply phase corrections on-the-fly
**Rejected Because**:
- Performance impact on 10k inserts/second requirement
- Complex view logic for historical corrections
- Inconsistent query performance

### 2. Separate Correction Table
**Alternative**: Store corrections separately and apply during queries
**Rejected Because**:
- Query complexity increases significantly
- Performance degradation for analytical queries
- Difficult to maintain consistency

### 3. No Historical Updates
**Alternative**: Only correct future measurements
**Rejected Because**:
- Historical analysis becomes inaccurate
- Business requirement for complete historical accuracy
- Audit and compliance issues

## Implementation Considerations

### Performance Optimization
- **Batch Processing**: Process phase updates in batches to minimize impact
- **Parallel Processing**: Use parallel execution for large updates
- **Indexing**: Ensure proper indexes on update keys

### Data Validation
- **Pre-Update Validation**: Validate phase change before execution
- **Post-Update Verification**: Verify update completeness
- **Rollback Procedures**: Maintain ability to reverse changes

### Monitoring and Alerting
- **Update Progress**: Monitor large update operations
- **Performance Impact**: Alert on performance degradation
- **Data Quality**: Validate data consistency after updates

## Business Impact

### Positive Impacts
- **Accurate Historical Analysis**: Correct phase assignments enable accurate trend analysis
- **Compliance**: Meets audit and regulatory requirements
- **Data Quality**: Maintains high data quality standards
- **User Trust**: Users can rely on historical data accuracy

### Risk Mitigation
- **Testing**: Thorough testing in non-production environments
- **Backup**: Complete backups before major phase corrections
- **Documentation**: Clear documentation of all phase changes
- **Training**: User training on new phase assignment processes
