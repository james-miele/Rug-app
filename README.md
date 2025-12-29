# 🧶 Rug Identifier - AI-Powered Rug Analysis

A simple web application that uses Claude's vision API to identify and analyze rugs from photos.

## Features

- **Image Upload**: Upload rug photos via click or drag-and-drop
- **AI Vision Analysis**: Uses Claude 3.5 Sonnet's vision capabilities to analyze rugs
- **Detailed Information**: Get insights about:
  - Rug type and classification (Persian, Turkish, Kilim, Moroccan, etc.)
  - Geographic origin and region
  - Weaving style and techniques
  - Pattern descriptions and cultural significance
  - Historical background
  - Typical materials used
  - Cultural and symbolic meanings

## How to Use

### 1. Get an Anthropic API Key

1. Visit [console.anthropic.com](https://console.anthropic.com/)
2. Sign up or log in
3. Navigate to API Keys
4. Create a new API key
5. Copy your key (starts with `sk-ant-api03-...`)

### 2. Run the Application

Simply open `index.html` in your web browser:

```bash
# On Linux/Mac
open index.html

# Or just double-click the file
```

### 3. Use the App

1. **Enter your API key** in the input field at the top (it's stored securely in your browser's local storage)
2. **Upload a rug photo** by clicking the upload area or dragging and dropping an image
3. **Click "Analyze Rug"** to send the image to Claude's vision API
4. **View the results** with detailed information about your rug

## Privacy & Security

- Your API key is stored only in your browser's local storage
- The key is never sent anywhere except directly to Anthropic's API
- Images are processed in real-time and not stored on any server
- All processing happens client-side in your browser

## Requirements

- Modern web browser (Chrome, Firefox, Safari, Edge)
- Internet connection (to call the Claude API)
- Anthropic API key

## API Costs

This app uses Claude 3.5 Sonnet. Check [Anthropic's pricing page](https://www.anthropic.com/pricing) for current rates. Each image analysis typically costs a few cents.

## Technical Details

- **Model**: Claude 3.5 Sonnet (claude-3-5-sonnet-20241022)
- **API Version**: 2023-06-01
- **Framework**: Vanilla HTML/CSS/JavaScript (no dependencies!)
- **Image Processing**: Base64 encoding for API transmission

## Troubleshooting

**"Please enter your Anthropic API key"**
- Make sure you've pasted your API key in the input field at the top

**"API request failed"**
- Verify your API key is correct
- Check that you have API credits available
- Ensure you have internet connectivity

**Image won't upload**
- Make sure the file is a valid image format (JPG, PNG, etc.)
- Try a different image or reduce the file size

## License

MIT License - Feel free to modify and use as needed!
