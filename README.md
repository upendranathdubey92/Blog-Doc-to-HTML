# Document to HTML IDE

A powerful document-to-HTML converter with AI-powered content parsing designed for Space-O Technologies blog format.

## Features

- **AI-Powered Content Processing**: Uses Groq API for intelligent document parsing
- **Multiple Input Formats**: Support for various document formats including Word documents
- **Blog Format Optimization**: Specifically designed for Space-O Technologies blog structure
- **Real-time Conversion**: Instant document processing and HTML generation
- **Web-based Interface**: Easy-to-use frontend for document uploads and conversion
- **Template System**: Built-in templating for consistent blog formatting

## Getting Started

### Prerequisites

- Node.js (version 14.0.0 or higher)
- npm or yarn package manager

### Installation

1. Clone or download this repository
2. Navigate to the project directory
3. Install dependencies:
   ```bash
   npm install
   ```

### Running the Application

Start the development server:
```bash
npm start
```

The application will be available at:
- Frontend: http://localhost:3000
- AI Parsing: Enabled by default

## Project Structure

```
├── api/
│   └── parse.js          # API endpoint for document parsing
├── index.html            # Main frontend interface
├── server.js             # Express server configuration
├── main.js               # Frontend JavaScript logic
├── document-parser.js    # Core document parsing functionality
├── ai-parser.js          # AI-powered content processing
├── template-system.js    # Blog template management
├── section-detector.js   # Document section analysis
├── url-fetcher.js        # URL content fetching
└── package.json          # Project dependencies and scripts
```

## Dependencies

- **Express**: Web server framework
- **Groq SDK**: AI content processing
- **Mammoth**: Word document processing
- **JSDOM**: HTML parsing and manipulation
- **Multer**: File upload handling
- **Marked**: Markdown processing
- **CORS**: Cross-origin resource sharing

## Usage

1. Open the web interface at http://localhost:3000
2. Upload your document using the file upload interface
3. The AI parser will process the content and generate HTML output
4. Download or copy the generated HTML code

## Configuration

The application can be configured through environment variables for:
- AI API keys
- Server port settings
- Processing timeouts

## Deployment

This project is configured for deployment on Vercel with optimized function settings for document processing.

## License

MIT License

## Author

Space-O Technologies
# Blog-Doc-to-HTML
