# Step 5: Hierarchical Panel Structure Implementation

## Problem Statement
Panels can have parent-child relationships creating a hierarchy through the breaker.downstream_panel_id relationship. This hierarchy affects:
- Power distribution queries
- Equipment location queries  
- Maintenance and troubleshooting
- Billing and reporting

## Hierarchical Structure Design

### Approach: Modified Preorder Tree Traversal (MPTT) with Path Storage

**Strategy**: Combine MPTT with stored hierarchy paths for optimal query performance.

### Data Model Implementation

The Panel table already includes hierarchical fields:
- `parent_panel_id`: Direct parent reference
- `hierarchy_level`: Depth in hierarchy (0 = root)
- `hierarchy_path`: Full path from root (e.g., "/1/5/12/")

### Hierarchy Management

#### 1. Adding New Panels
```sql
-- Add new panel to hierarchy
INSERT INTO Panel (
    panel_name, building_id, parent_panel_id, 
    hierarchy_level, hierarchy_path, source_panel_id,
    effective_date, is_current
) VALUES (
    'Sub Panel A', @building_id, @parent_panel_id,
    @parent_level + 1, CONCAT(@parent_path, @new_panel_id, '/'),
    'PANEL_001', NOW(), true
);
```

#### 2. Moving Panels in Hierarchy
```sql
-- Update panel hierarchy (requires updating all descendants)
UPDATE Panel 
SET parent_panel_id = @new_parent_id,
    hierarchy_level = @new_level,
    hierarchy_path = @new_path
WHERE panel_id = @panel_id;

-- Update all descendant paths and levels
UPDATE Panel 
SET hierarchy_level = hierarchy_level + (@new_level - @old_level),
    hierarchy_path = REPLACE(hierarchy_path, @old_path, @new_path)
WHERE hierarchy_path LIKE CONCAT(@old_path, '%');
```

#### 3. Removing Panels
```sql
-- Remove panel (cascade to children or reassign)
-- Option 1: Reassign children to parent
UPDATE Panel 
SET parent_panel_id = @parent_panel_id,
    hierarchy_level = hierarchy_level - 1,
    hierarchy_path = REPLACE(hierarchy_path, @removed_path, @parent_path)
WHERE parent_panel_id = @panel_id;

-- Option 2: Mark as inactive (soft delete)
UPDATE Panel 
SET is_current = false,
    expiry_date = NOW()
WHERE panel_id = @panel_id;
```

## Query Patterns

### 1. Top Level Panels in Building
```sql
-- Get all root panels for a building
SELECT p.* 
FROM Panel p
WHERE p.building_id = @building_id 
AND p.hierarchy_level = 0
AND p.is_current = true;
```

### 2. Direct Children/Parents
```sql
-- Get direct children of a panel
SELECT p.* 
FROM Panel p
WHERE p.parent_panel_id = @panel_id
AND p.is_current = true;

-- Get direct parent of a panel
SELECT p.* 
FROM Panel p
WHERE p.panel_id = (
    SELECT parent_panel_id 
    FROM Panel 
    WHERE panel_id = @panel_id 
    AND is_current = true
);
```

### 3. All Descendants/Ancestors
```sql
-- Get all descendants of a panel (using hierarchy_path)
SELECT p.* 
FROM Panel p
WHERE p.hierarchy_path LIKE CONCAT(
    (SELECT hierarchy_path FROM Panel WHERE panel_id = @panel_id), '%'
)
AND p.panel_id != @panel_id
AND p.is_current = true;

-- Get all ancestors of a panel
SELECT p.* 
FROM Panel p
WHERE @panel_path LIKE CONCAT(p.hierarchy_path, '%')
AND p.panel_id != @panel_id
AND p.is_current = true;
```

### 4. Hierarchy Depth for Building
```sql
-- Get maximum hierarchy depth for a building
SELECT MAX(hierarchy_level) as max_depth
FROM Panel p
WHERE p.building_id = @building_id
AND p.is_current = true;

-- Get hierarchy depth distribution
SELECT hierarchy_level, COUNT(*) as panel_count
FROM Panel p
WHERE p.building_id = @building_id
AND p.is_current = true
GROUP BY hierarchy_level
ORDER BY hierarchy_level;
```

## Hierarchy Update Procedures

### 1. Moving Panels in Hierarchy
```sql
DELIMITER $$
CREATE PROCEDURE MovePanelInHierarchy(
    IN p_panel_id INT,
    IN p_new_parent_id INT
)
BEGIN
    DECLARE v_old_path VARCHAR(1000);
    DECLARE v_new_path VARCHAR(1000);
    DECLARE v_old_level INT;
    DECLARE v_new_level INT;
    DECLARE v_level_diff INT;
    
    -- Get current panel information
    SELECT hierarchy_path, hierarchy_level 
    INTO v_old_path, v_old_level
    FROM Panel 
    WHERE panel_id = p_panel_id AND is_current = true;
    
    -- Get new parent information
    SELECT hierarchy_path, hierarchy_level 
    INTO v_new_path, v_new_level
    FROM Panel 
    WHERE panel_id = p_new_parent_id AND is_current = true;
    
    SET v_new_path = CONCAT(v_new_path, p_panel_id, '/');
    SET v_new_level = v_new_level + 1;
    SET v_level_diff = v_new_level - v_old_level;
    
    -- Update the moved panel
    UPDATE Panel 
    SET parent_panel_id = p_new_parent_id,
        hierarchy_level = v_new_level,
        hierarchy_path = v_new_path
    WHERE panel_id = p_panel_id AND is_current = true;
    
    -- Update all descendants
    UPDATE Panel 
    SET hierarchy_level = hierarchy_level + v_level_diff,
        hierarchy_path = REPLACE(hierarchy_path, v_old_path, v_new_path)
    WHERE hierarchy_path LIKE CONCAT(v_old_path, '%')
    AND panel_id != p_panel_id
    AND is_current = true;
    
END$$
DELIMITER ;
```

### 2. Adding New Panels
```sql
DELIMITER $$
CREATE PROCEDURE AddPanelToHierarchy(
    IN p_panel_name VARCHAR(255),
    IN p_building_id INT,
    IN p_parent_panel_id INT,
    IN p_source_panel_id VARCHAR(50)
)
BEGIN
    DECLARE v_parent_path VARCHAR(1000);
    DECLARE v_parent_level INT;
    DECLARE v_new_panel_id INT;
    
    -- Get parent information
    SELECT hierarchy_path, hierarchy_level 
    INTO v_parent_path, v_parent_level
    FROM Panel 
    WHERE panel_id = p_parent_panel_id AND is_current = true;
    
    -- Insert new panel
    INSERT INTO Panel (
        panel_name, building_id, parent_panel_id,
        hierarchy_level, hierarchy_path, source_panel_id,
        effective_date, is_current
    ) VALUES (
        p_panel_name, p_building_id, p_parent_panel_id,
        v_parent_level + 1, CONCAT(v_parent_path, LAST_INSERT_ID(), '/'),
        p_source_panel_id, NOW(), true
    );
    
    -- Update hierarchy_path with actual panel_id
    SET v_new_panel_id = LAST_INSERT_ID();
    UPDATE Panel 
    SET hierarchy_path = CONCAT(v_parent_path, v_new_panel_id, '/')
    WHERE panel_id = v_new_panel_id;
    
END$$
DELIMITER ;
```

### 3. Maintaining Referential Integrity
```sql
-- Trigger to validate hierarchy integrity
DELIMITER $$
CREATE TRIGGER validate_panel_hierarchy
BEFORE UPDATE ON Panel
FOR EACH ROW
BEGIN
    -- Prevent circular references
    IF NEW.parent_panel_id = NEW.panel_id THEN
        SIGNAL SQLSTATE '45000' SET MESSAGE_TEXT = 'Panel cannot be its own parent';
    END IF;
    
    -- Check if parent exists and is current
    IF NOT EXISTS (
        SELECT 1 FROM Panel 
        WHERE panel_id = NEW.parent_panel_id 
        AND is_current = true
    ) THEN
        SIGNAL SQLSTATE '45000' SET MESSAGE_TEXT = 'Parent panel does not exist or is not current';
    END IF;
    
    -- Validate hierarchy level
    IF NEW.hierarchy_level < 0 THEN
        SIGNAL SQLSTATE '45000' SET MESSAGE_TEXT = 'Hierarchy level cannot be negative';
    END IF;
    
END$$
DELIMITER ;
```

## Performance Optimizations

### Indexing Strategy
```sql
-- Primary indexes for hierarchy queries
CREATE INDEX idx_panel_hierarchy_path ON Panel(hierarchy_path);
CREATE INDEX idx_panel_parent_id ON Panel(parent_panel_id);
CREATE INDEX idx_panel_level ON Panel(hierarchy_level);
CREATE INDEX idx_panel_building_level ON Panel(building_id, hierarchy_level);

-- Composite index for common queries
CREATE INDEX idx_panel_building_current ON Panel(building_id, is_current, hierarchy_level);
```

### Query Optimization
- **Path-based Queries**: Use hierarchy_path for descendant/ancestor queries
- **Level-based Filtering**: Use hierarchy_level for depth-based queries
- **Current State Filtering**: Always filter by is_current = true
- **Building Isolation**: Filter by building_id for multi-tenant queries

## Alternative Approaches Considered

### 1. Adjacency List Only
**Alternative**: Use only parent_panel_id without path storage
**Rejected Because**:
- Recursive queries required for descendants/ancestors
- Poor performance for deep hierarchies
- Complex query logic

### 2. Nested Set Model
**Alternative**: Use left/right boundaries for hierarchy
**Rejected Because**:
- Complex updates when moving nodes
- Difficult to maintain with concurrent updates
- Not suitable for high-volume inserts

### 3. Closure Table
**Alternative**: Store all ancestor-descendant relationships
**Rejected Because**:
- High storage overhead
- Complex maintenance procedures
- Overkill for this use case

## Business Impact

### Positive Impacts
- **Efficient Queries**: Fast hierarchy traversal for reporting
- **Maintenance**: Easy to reorganize panel structure
- **Scalability**: Handles deep hierarchies efficiently
- **Data Integrity**: Maintains referential integrity

### Implementation Considerations
- **Migration**: Existing data needs hierarchy path calculation
- **Training**: Users need training on new hierarchy concepts
- **Monitoring**: Monitor hierarchy update performance
- **Backup**: Ensure hierarchy consistency in backups

## Monitoring and Maintenance

### Key Metrics
- **Hierarchy Depth**: Monitor maximum hierarchy levels
- **Update Performance**: Track hierarchy modification times
- **Query Performance**: Monitor hierarchy query execution times
- **Data Integrity**: Regular validation of hierarchy consistency

### Maintenance Tasks
- **Path Validation**: Regular validation of hierarchy paths
- **Level Consistency**: Ensure hierarchy levels match paths
- **Orphan Detection**: Find panels with invalid parent references
- **Performance Tuning**: Optimize indexes based on query patterns
