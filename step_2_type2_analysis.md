# Step 2: Type 2 SCD Analysis and Implementation

## Type 2 SCD Analysis by Dimension

### Account Dimension
**Type 2 Decision**: YES - Implemented
**Reasoning**:
- Account names can change over time (mergers, acquisitions, rebranding)
- Historical reporting needs to maintain original account names
- Business requirement for point-in-time analysis
**Changes Tracked**: account_name
**Query Pattern**: Current state via is_current flag, historical via effective_date range

### Building Dimension  
**Type 2 Decision**: YES - Implemented
**Reasoning**:
- Building names, addresses, and timezones can change
- Critical for historical power consumption analysis
- Maintenance and billing require historical building information
**Changes Tracked**: building_name, address, timezone
**Query Pattern**: Current state for operational queries, historical for trend analysis

### Panel Dimension
**Type 2 Decision**: YES - Implemented
**Reasoning**:
- Panel names can change during maintenance or upgrades
- Hierarchy relationships may change (panels moved between buildings)
- Critical for historical power distribution analysis
**Changes Tracked**: panel_name, building_id, parent_panel_id, hierarchy_level, hierarchy_path
**Query Pattern**: Current hierarchy for operational queries, historical for change tracking

### Breaker Dimension
**Type 2 Decision**: YES - Implemented
**Reasoning**:
- Breaker names and ratings can change during maintenance
- Panel assignments may change during electrical work
- Downstream panel relationships can change
**Changes Tracked**: breaker_name, rating, panel_id, downstream_panel_id
**Query Pattern**: Current state for safety queries, historical for maintenance tracking

### Equipment Dimension
**Type 2 Decision**: YES - Implemented
**Reasoning**:
- Equipment end_use and location can change
- Critical for energy efficiency analysis over time
- Maintenance tracking requires historical equipment information
**Changes Tracked**: end_use, location, breaker_id
**Query Pattern**: Current state for operational queries, historical for efficiency analysis

### Circuit Dimension
**Type 2 Decision**: YES - Implemented
**Reasoning**:
- Phase assignments can be corrected (A→B→C changes)
- Sensor assignments may change during maintenance
- Critical for historical voltage analysis
**Changes Tracked**: phase, sensor_id, breaker_id, is_active
**Query Pattern**: Current state for real-time monitoring, historical for phase correction analysis

### Sensor Dimension
**Type 2 Decision**: YES - Implemented
**Reasoning**:
- Sensor names can change during maintenance
- Important for historical measurement traceability
- Audit requirements for sensor changes
**Changes Tracked**: sensor_name
**Query Pattern**: Current state for operational queries, historical for audit trails

## Type 2 SCD Implementation Details

### Standard SCD Fields
All Type 2 dimensions include:
- `effective_date`: When the record becomes valid
- `expiry_date`: When the record expires (NULL for current)
- `is_current`: Boolean flag for current record identification
- `source_[entity]_id`: Original system identifier for traceability

### Current State Access Pattern
```sql
-- Get current account information
SELECT * FROM Account WHERE is_current = true;

-- Get current building for a specific account
SELECT b.* FROM Building b 
JOIN Account a ON b.account_id = a.account_id 
WHERE a.is_current = true AND b.is_current = true;
```

### Historical Query Pattern
```sql
-- Get account history for a specific date
SELECT * FROM Account 
WHERE source_account_id = 'ACC001' 
AND effective_date <= '2024-01-01' 
AND (expiry_date > '2024-01-01' OR expiry_date IS NULL);

-- Get all historical changes for a circuit
SELECT * FROM Circuit 
WHERE source_circuit_id = 'CIRC001' 
ORDER BY effective_date;
```

## Performance Implications

### Storage Overhead
- **Estimated Increase**: 30-40% storage overhead
- **Justification**: Historical tracking provides significant business value
- **Mitigation**: Partitioning and archiving strategies

### Query Performance
- **Current State Queries**: Optimized with is_current index
- **Historical Queries**: May require date range filtering
- **Mitigation**: Composite indexes on (source_id, effective_date, expiry_date)

### Insert Performance
- **Impact**: Minimal impact on 10k inserts/second requirement
- **Reasoning**: Dimension changes are infrequent compared to fact table inserts
- **Mitigation**: Batch processing for dimension updates

## Alternative Approaches Considered

### Type 1 SCD (Overwrite)
**Alternative**: Update records in place
**Rejected Because**:
- Loses historical information
- Cannot track phase assignment corrections
- Audit requirements not met

### Type 3 SCD (Add Columns)
**Alternative**: Add previous value columns
**Rejected Because**:
- Limited to one historical value
- Insufficient for complex change tracking
- Phase corrections require full history

### Hybrid Approach
**Alternative**: Type 1 for some dimensions, Type 2 for others
**Rejected Because**:
- Inconsistent approach across dimensions
- Complex query patterns
- All dimensions have legitimate change tracking needs

## Maintenance Considerations

### Data Quality
- Ensure only one current record per source entity
- Validate effective_date < expiry_date
- Handle overlapping date ranges

### Performance Monitoring
- Monitor query performance on historical data
- Implement appropriate indexing strategies
- Consider archiving old historical records

### ETL Process
- Implement change detection logic
- Handle late-arriving dimension changes
- Maintain referential integrity during updates
