# OAPE - Organization and Assistance for Writers

OAPE is a writing software developed with Electron that offers a rich text editor (RichText) with integrated artificial intelligence assistance, using Google’s Gemini API.

![OAPE Software](https://i.postimg.cc/RCgNk9VK/Captura-de-tela-de-2025-09-15-16-47-37.png)

## Key Features

- **Advanced RichText Editor**: Based on Quill.js, it offers full text formatting, including:
  - Headings (H1, H2, H3)
  - Basic formatting (bold, italic, underline, strikethrough)
  - Text and background colors
  - Ordered and unordered lists
  - Text alignment
  - Links, quotes, and code blocks

- **Integrated AI Assistance**: 
  - Integration with Gemini 2.0 Flash API
  - Analysis and suggestions to improve text
  - Guidance based on the Portuguese Language Orthographic Agreement
  - Focus on enhancing existing content, not creating from scratch

- **Intuitive Interface**: 
  - Design inspired by editors like Microsoft Word and LibreOffice
  - Clean and professional interface
  - Dedicated button for accessing the AI
  - Modal window to display AI responses

- **Secure Configuration**: 
  - Secure storage of the user’s API key
  - Dedicated settings interface
  - Configuration persistence across sessions

## System Requirements

- Node.js 16 or higher
- Operating system: Windows, macOS, or Linux

## Installation and Usage

### For Developers

1. Clone or download the project
2. Install the dependencies:
   ```bash
   npm install
3. Run the projct:
  ```bash
  npm start
  ```

## Obtaining a Gemini API Key

1. Visit [Google AI Studio](https://aistudio.google.com/app/apikey)
2. Log in with your Google account
3. Create a new API key
4. Copy the key and paste it into OAPE’s settings

## How to Use the AI Assistance

1. Write your text in the editor
2. Click the "AI" button in the toolbar
3. The content will be automatically copied to the clipboard
4. The AI will analyze your text and provide improvement suggestions
5. The suggestions will appear in a modal window

## Technologies Used

- **Electron**: Framework for desktop applications
- **Quill.js**: Rich text editor
- **Google Generative AI**: API for Gemini integration
- **Electron Store**: Secure configuration storage
- **HTML/CSS/JavaScript**: User interface

## Support

For technical support or suggestions, contact the OAPE team.
