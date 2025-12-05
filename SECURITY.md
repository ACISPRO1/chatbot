# Security Policy

## Making This Repository Private

This repository contains a chatbot application that uses OpenAI API keys. To protect your implementation and API usage:

### How to Change Repository Visibility to Private

1. Navigate to your repository on GitHub
2. Click on **Settings** (repository settings, not account settings)
3. Scroll down to the **Danger Zone** section at the bottom
4. Click on **Change repository visibility**
5. Select **Make private**
6. Follow the confirmation prompts to complete the change

### Why Make This Private?

- **Protect your implementation details**: Keep your specific chatbot logic and customizations private
- **Prevent unauthorized access**: Ensure only authorized collaborators can view and modify the code
- **Security through obscurity**: While not a primary security measure, limiting visibility can reduce exposure

## Protecting Sensitive Information

### API Keys and Secrets

**Never commit API keys or secrets to the repository**, even if it's private.

#### Recommended Approach:

1. **For local development**: Use `.streamlit/secrets.toml` (already in `.gitignore`)
   ```toml
   # .streamlit/secrets.toml
   OPENAI_API_KEY = "your-api-key-here"
   ```

2. **For Streamlit Cloud**: Use the Streamlit Cloud secrets management interface
   - Go to your app settings on Streamlit Cloud
   - Add secrets in the "Secrets" section

3. **For other deployments**: Use environment variables
   ```bash
   export OPENAI_API_KEY="your-api-key-here"
   ```

### Files Already Protected

The `.gitignore` file already excludes:
- `.streamlit/secrets.toml` - Streamlit secrets
- `.env` - Environment variables
- `*.log` - Log files that might contain sensitive data

### What to Do If You Accidentally Commit a Secret

1. **Immediately rotate/revoke the exposed secret** (generate a new API key)
2. Remove the secret from git history using tools like `git-filter-branch` or `BFG Repo-Cleaner`
3. Force push the cleaned history (only if safe to do so)
4. Notify team members to fetch the updated history

## Reporting a Vulnerability

If you discover a security vulnerability in this application, please report it responsibly:

1. **Do not** open a public issue
2. Contact the repository maintainers directly
3. Provide details about the vulnerability and steps to reproduce

## Security Best Practices

1. **Keep dependencies updated**: Regularly update `streamlit` and `openai` packages
   ```bash
   pip install --upgrade streamlit openai
   ```

2. **Review API usage**: Monitor your OpenAI API usage to detect unauthorized access

3. **Use environment-specific keys**: Use different API keys for development and production

4. **Implement rate limiting**: Consider adding rate limiting to prevent abuse

5. **Regular security audits**: Periodically review access logs and repository permissions
