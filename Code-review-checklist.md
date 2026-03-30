# Reviewer Workflow (Tom)

## 1. Get Latest State
- git checkout main
- git pull origin main

## 2. Fetch Branch
- git fetch origin
- Identify the new branch

## 3. Check Out Branch
- git checkout <branch-name>

## 4. Review Changes
Check:
- Scope matches branch purpose
- Tests are appropriate and not duplicated
- Code is clean and focused
- No unnecessary complexity

Optional:
- git diff main...<branch-name>

## 5. Run Tests
- Run translation tests
- Run structure tests
- Confirm no regressions

## 6. Sanity Check Edge Cases
Spot check:
- pronouns
- agreement (singular/plural)
- imperatives
- unusual word order

## 7. Merge or Request Changes

### If acceptable:
- git checkout main
- git merge <branch-name>

### If not:
- Provide specific feedback
- Suggest test cases where needed

## 8. Push Main
- git push origin main

## 9. Clean Up Branch
- git branch -d <branch-name>
- git push origin --delete <branch-name> (optional)

## 10. Notify Contributor
- Confirm merge
- Instruct to pull latest main

---

## Reviewer Guidelines
- Prefer small, focused branches
- Do not merge unrelated changes together
- Tests should clearly reflect behavior
- Any behavior change must be tested
- Be cautious with agreement and structure logic