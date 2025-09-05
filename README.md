## 🚀 Setup Instructions:

1. **Save this script as "ai" or "mistral-cli" in**

```
~/.local/bin/ai
```

and make it executable

```
chmod +x ~/.local/bin/ai
```

2. **Set your Mistral API key**:

```bash
export MISTRAL_API_KEY="your-mistral-api-key-here"
```
> or add to `.bashrc` for persistence:

```
echo 'export MISTRAL_API_KEY="your-mistral-api-key-here"' >> ~/.bashrc
```

3. **Test it**:
   ```bash
   ai "Hello, how are you?"
   ai -i  # Interactive mode
   ```

## 🎯 Features:

- **Single questions**: `ai "What is Python?"`
- **Interactive mode**: `ai -i` 
- **System prompts**: `ai -s "You are a coding expert" "How to sort a list?"`
- **Different models**: `ai -m mistral-large-latest "Explain quantum computing"`
- **French touch**: Says "Au revoir!" when exiting 😊

## 📱 Available Models:
- `mistral-small-latest` (default) - Fast and efficient
- `mistral-medium-latest` - Balanced performance  
- `mistral-large-latest` - Most capable

## 🔧 Usage Examples:
```bash
ai "What's the weather like in Paris?"
ai -m mistral-large-latest "Explain machine learning"
ai -s "You are a French tutor" -i
```

The tool is clean, focused only on Mistral, and ready to use with your free API key.
