# Step 5: Hierarchical Structure

## Objective

Efficiently handle panel hierarchy and include it in the data model.

## Context

Panels can have parent-child relationships creating a hierarchy:
- Sub-panels. This is related through the breaker.downstream_panel_id but is ultimately a relationship between parent panel and child panel. Important distinction to note.

This hierarchy affects:
- Power distribution queries
- Equipment location queries
- Maintenance and troubleshooting
- Billing and reporting

## Tasks

### 1. Design Hierarchical Structure

Choose an approach to handling the hierarchy and implement into [data_model.mermaid](./data_model.mermaid).

### 2. Design Query Patterns
- How to query top level panels in a hierarchy for a given building?
- How to query direct children/parents for a given panel?
- How to query all descendants/ancestors for a given panel?
- How to query hierarchy depth for a given building?

### 3. Handle Hierarchy Updates

Describe how you would handle the following updates:
- Moving panels in hierarchy
- Adding new panels
- Removing panels
- Maintaining referential integrity


### 4. Commit Your Work
```bash
git add .
git commit -m "Step 5: Implemented hierarchical panel structure"
```

## Success Criteria
- [ ] Hierarchy model chosen and implemented
- [ ] Query patterns designed
- [ ] Update procedures created
- [ ] Commit made


## Challenge Complete!
If you've reached this step, congratulations! You've completed the progressive data modeling challenge.

## Final Steps
1. Create a summary document of your complete solution
2. Document any remaining challenges or improvements
3. Make a final commit with your complete solution
