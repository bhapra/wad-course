# Faculty publishing checklist

1. Extract the ZIP to a temporary folder. Keep the existing Git repository and its `.git` directory.
2. Replace the old tracked course files with the new package contents. Explicitly remove the old `ecommerce`, `blog-cms` and `social-network` folders inside Week 1 `3-capstone-step`, and obsolete Word drafts in `start-here`.
3. Run `git status`, `git add -A`, `git commit -m "Align course with dedicated capstone repositories"`, and `git push`. Do not force-push.
4. Check the GitHub course README and project links. Project weekly-task additions are a separate release.
5. The squad PDF is excluded because it contains student names and roll numbers. Share it privately through the official WAD WhatsApp group. If previously published, remove it from Git history as well.
