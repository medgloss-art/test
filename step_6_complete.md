# Step 6: Complete and Submit

## Objective

Package your completed data modeling challenge and submit it to jobs@verdigris.co.

## Tasks

### 1. Verify Your Work

Ensure you have:
- [ ] All 5 previous steps completed
- [ ] Commits made after each step
- [ ] `data_model.mermaid` updated through all steps
- [ ] `WHOAMI.md` with your information

### 2. Clean Up Repository

Remove any temporary files:
```bash
# Remove any .DS_Store files
find . -name ".DS_Store" -delete

# Remove any temporary files
rm -f *.tmp *.log

# Check git status
git status
```

### 3. Package Your Solution

Create a zip file with your complete solution:
```bash
cd ..

# Create zip file with your name
zip -r "data_modeling_challenge_[YOUR_NAME].zip" challenge/

# Verify the zip file was created
ls -la *.zip
```

### 5. Submit Your Solution

Email your solution to **jobs@verdigris.co** with:
- **Subject**: Data Modeling Challenge Submission - [Your Name]
- **Attachment**: The zip file you created
- **Body**: Brief summary of your thoughts about the process of the challenge.

## What Happens Next

1. **Review Process**: The Verdigris team will review your solution
2. **Follow-up**: You may be contacted with a discussion to move forward in the interview process
3. **On-Site Interview**: If you are selected for an on-site interview, you will be contacted with a date and time. We'll ask you follow up questions about your solution at that interview.

## Final Notes

Congratulations on completing the data modeling challenge! This challenge was designed to test your ability to:
- Design scalable data models
- Handle complex business requirements
- Make trade-offs under time pressure
- Communicate technical decisions clearly

Your solution demonstrates your data engineering skills and problem-solving approach. Good luck with your application!

