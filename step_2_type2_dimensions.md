# Step 2: Type 2 Dimensions

## Objective

Identify which dimensions should be Type 2 SCD and implement them in the data model.

## Context

Some dimensions in your system will change over time. You need to track these changes historically while maintaining current state access.

## Tasks

### 1. Analyze Dimensions

For each attribute in our [data_model.mermaid](./data_model.mermaid) file, determine if it should be Type 1 or  Type 2. Explain your reasoning.

``` mermaid
    Account {
        int id PK
        string name
    }
    
    Building {
        int id PK
        int account_id FK
        string name
        string timezone
        string address
    }
    
    Panel {
        int id PK
        string name
        int building_id FK
    }
    
    Breaker {
        int id PK
        string name
        int rating
        int panel_id FK
        int downstream_panel_id FK
    }
    
    Equipment {
        int id PK
        int breaker_id FK
        string end_use
        string location
    }
    
    Circuit {
        int id PK
        int sensor_id FK
        int breaker_id FK
        boolean active_phase "A, B, C"
    }
```

### 2. Implement Type 2 SCD

In you [data_model.mermaid](./data_model.mermaid) file, implement the Type 2 SCD fields for the attributes that need historical tracking.

### 3. Document Type 2 Decisions

For each dimension, explain:
- Why Type 2 was chosen (or not chosen)
- What changes are being tracked
- How historical queries will work
- Performance implications

### 4. Commit Your Work
```bash
git add .
git commit -m "Step 2: Implemented Type 2 SCD for historical tracking"
```

## Success Criteria
- [ ] Type 2 dimensions identified
- [ ] Schema updated with Type 2 fields
- [ ] Current state access designed
- [ ] Historical query patterns documented
- [ ] Commit made

## Next Step
Proceed to Step 3: Historical Phase Updates
