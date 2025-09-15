# Step 1: Basic Data Model

## Objective

Create a data model of one or more tables which includes the [relational.mermaid](./relational.mermaid) and [measurement.mermaid](./measurement.mermaid) data into a historical data model. Do not include hierarchical relationships.

## Context
You're building a data model for an electrical monitoring system that processes:
- 10,000 inserts per second
- Sensor measurements for phases A, B, C
- Circuit configuration data
- Equipment and breaker information

## Tasks

### 1. Design Basic Schema

Modify the [data_model.mermaid](./data_model.mermaid) file that includes the data model for the electrical monitoring system. Include the relationships between the tables.

### 2. Document Design Decisions

For each table, explain:
- Why this structure was chosen
- Alternative approaches considered
- Trade-offs made

### 3. Commit Your Work
```bash
git add .
git commit -m "Step 1: Basic data model with relational and metrics tables"
```

## Success Criteria
- [ ] All tables defined with proper data types
- [ ] Relationships clearly documented
- [ ] Design decisions documented
- [ ] Schema files created
- [ ] Commit made

## Next Step
Proceed to Step 2: Type 2 Dimensions
