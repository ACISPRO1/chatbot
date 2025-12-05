# 💬 Chatbot template

A simple Streamlit app that shows how to build a chatbot using OpenAI's GPT-3.5.

[![Open in Streamlit](https://static.streamlit.io/badges/streamlit_badge_black_white.svg)](https://chatbot-template.streamlit.app/)

## 🔒 Privacy Notice

**Important:** If you're using this repository for production or want to keep your implementation private, consider making this repository private. See [SECURITY.md](SECURITY.md) for detailed instructions on how to change repository visibility and protect sensitive information.

### How to run it on your own machine

1. Install the requirements

   ```
   $ pip install -r requirements.txt
   ```

2. Run the app

   ```
   $ streamlit run streamlit_app.py
   ```

## 🔐 Security Best Practices

- **Never commit API keys**: Store your OpenAI API key in `.streamlit/secrets.toml` (already excluded by `.gitignore`)
- **Make repository private**: For production use, change repository visibility to private in GitHub settings
- **Monitor API usage**: Regularly check your OpenAI API usage to detect any unauthorized access
- **Keep dependencies updated**: Run `pip install --upgrade streamlit openai` periodically

For detailed security guidelines and instructions on making this repository private, see [SECURITY.md](SECURITY.md).
