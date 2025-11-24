# Practice Question Generator

A modern, interactive practice question generator for SAT and GED preparation. Features smooth animations, automatic retries, and proper mathematical rendering using MathJax.

## Features

- **Test Selection**: Choose between SAT and GED tests
  - SAT: Reading and Writing, Math sections
  - GED: English, Math, Science, Social Studies subjects

- **AI-Generated Questions**: Questions are generated using an external API (n8n webhook) with random seeds for variety

- **Mathematical Rendering**: LaTeX expressions are rendered using MathJax for proper formula display

- **Smooth Animations**:
  - Page load fade-in animation
  - Interactive button hover effects
  - Animated background gradient flow
  - Modal entrance effects
  - Quiz option click animations

- **Reliable Loading**:
  - 5-second timeout with automatic retry mechanism
  - Loading spinners and user feedback
  - Error handling with user-friendly messages

- **Responsive Design**:
  - Mobile-friendly interface
  - Dark mode support (default)
  - Modern CSS with CSS custom properties

- **Keyboard Support**: Press ESC to close modal

## Technologies Used

- **HTML5**: Semantic markup
- **CSS3**: Animations, gradients, responsive design
- **JavaScript (ES6)**: DOM manipulation, Fetch API, async/await
- **MathJax**: LaTeX mathematical rendering
- **Font Awesome Icons**: Visual enhancement
- **Fredoka Font**: Playful typography

## Usage

1. **Select Test Type**: Choose SAT or GED from the dropdown

2. **Choose Section/Subject**:
   - For SAT: Reading and Writing or Math
   - For GED: English, Math, Science, or Social Studies

3. **Generate Question**: Click "Unleash the Questions!" to generate a practice question

4. **Answer Options**: Click on answer choices for interaction (answers are revealed by clicking "Reveal Answer")

5. **Get Next Question**: Use the "Next Question" button to generate another question from the same category

6. **Close Modal**: Click the X button or press ESC to close the question modal

## Technical Implementation

### API Integration
- Uses n8n webhook endpoint for AI-powered question generation
- Sends `testType`, `seed`, and `questionType` parameters
- Handles HTTP responses and timeouts gracefully

### Math Rendering
- Loads MathJax asynchronously from CDN
- Processes LaTeX formatting in passages and questions
- Dynamically re-renders math after content updates

### Error Handling
- 5-second request timeout with AbortController
- Automatic retry on timeout (one retry attempt)
- User-friendly error messages for API failures

### UI Animations
- CSS keyframes for smooth transitions
- Transform-based interactions (scale, translate)
- Gradient background animation
- Hover and active state micro-animations

## File Structure

```
├── index.html          # Main application file
└── README.md           # This documentation file
```

## Browser Compatibility

- Modern browsers with ES6 support
- CSS Grid and Flexbox support
- Fetch API compatibility (IE/Edge require polyfills)
- MathJax requires JavaScript enabled

## Development

The application is self-contained in a single HTML file for simplicity. To modify:

1. Edit the HTML structure for layout changes
2. Modify CSS variables for theme customization
3. Update JavaScript for feature additions
4. Test with a local HTTP server (due to CORS restrictions)

## API Requirements

The application expects an API endpoint that accepts POST requests with:

```json
{
  "testType": "SAT" | "GED",
  "seed": number,
  "questionType": string (section/subject identifier)
}
```

And returns:

```json
{
  "output": "Question content with **Passage:** and **Question:** markers, LaTeX in \\(...\\), answers in A) B) C) D) format, correct answer marked with (((X)))"
}
```

## Styling Customization

The application uses CSS custom properties for easy theming:

- `--bg-body`: Background color
- `--bg-container`: Container background
- `--text-color`: Text color
- `--heading-color`: Accent color for headers
- `--shadow`: Shadow values

## License

This project is provided as-is for educational purposes. Feel free to fork and modify for your own use.
