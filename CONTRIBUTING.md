# Contributing to NotebookLM Covers

Thank you for your interest in contributing to NotebookLM Covers! This document provides guidelines and information for contributors.

## 🚀 Ways to Contribute

### Reporting Issues
- Check existing issues before creating a new one
- Use clear, descriptive titles
- Provide steps to reproduce the issue
- Include your environment details (OS, browser, FFmpeg version)

### Suggesting Features
- Check if the feature already exists or has been requested
- Describe the problem you're trying to solve
- Explain why this feature would be valuable
- Consider alternative solutions

### Code Contributions
- Fork the repository
- Create a feature branch from `main`
- Make your changes
- Test thoroughly
- Submit a pull request

## 🛠️ Development Setup

### Prerequisites
- Modern web browser (Chrome, Firefox, Safari, Edge)
- FFmpeg installed locally (for testing generated commands)
- Git

### Local Development
1. Clone the repository:
   ```bash
   git clone https://github.com/your-username/notebooklm-covers.git
   cd notebooklm-covers
   ```

2. Open `index.html` in your browser
   - No build process required
   - Changes are reflected immediately

3. Test FFmpeg commands locally
   - Place test audio and image files in the project directory
   - Run generated commands in terminal
   - Verify output files work as expected

## 📝 Coding Guidelines

### HTML/CSS/JavaScript Standards
- Use semantic HTML5 elements
- Follow consistent indentation (4 spaces)
- Use descriptive class names and IDs
- Keep JavaScript functions focused and well-documented
- Use modern ES6+ features when appropriate

### Code Style
- Use clear, descriptive variable and function names
- Add comments for complex logic
- Keep functions small and focused on single responsibilities
- Follow the existing code patterns in the project

### UI/UX Considerations
- Maintain the shadcn/ui design aesthetic
- Ensure mobile responsiveness
- Consider accessibility (alt text, keyboard navigation, screen readers)
- Test on multiple browsers and devices

## 🧪 Testing

### Manual Testing Checklist
- [ ] Test with different audio formats (MP3, M4A, AAC, WAV)
- [ ] Test with different image formats (JPG, PNG, GIF)
- [ ] Test with various image aspect ratios
- [ ] Verify FFmpeg commands work on your platform
- [ ] Test generated video files in different applications
- [ ] Check file size optimization
- [ ] Verify cross-platform compatibility

### FFmpeg Testing
```bash
# Test a generated command
ffmpeg -y -loop 1 -framerate 1 -i "test_cover.jpg" -i "test_audio.mp3" -c:v libx264 -preset veryslow -tune stillimage -crf 28 -c:a aac -b:a 128k -shortest -vf "scale=720:720:force_original_aspect_ratio=decrease,pad=720:720:(ow-iw)/2:(oh-ih)/2,format=yuv420p" -movflags +faststart "test_output.mp4"
```

## 🔄 Pull Request Process

1. **Fork and Clone**
   ```bash
   git checkout -b feature/your-feature-name
   ```

2. **Make Changes**
   - Follow the coding guidelines
   - Test thoroughly
   - Update documentation if needed

3. **Commit Changes**
   ```bash
   git add .
   git commit -m "feat: add your feature description"
   ```

4. **Push and Create PR**
   ```bash
   git push origin feature/your-feature-name
   ```
   Then create a pull request on GitHub

### PR Requirements
- Clear description of changes
- Reference any related issues
- Include screenshots for UI changes
- Test on multiple browsers
- Follow conventional commit format

## 📋 Commit Message Format

Use conventional commits:
```
type(scope): description

[optional body]

[optional footer]
```

Types:
- `feat`: New feature
- `fix`: Bug fix
- `docs`: Documentation changes
- `style`: Code style changes
- `refactor`: Code refactoring
- `test`: Testing related changes
- `chore`: Maintenance tasks

Examples:
```
feat: add support for WebM audio format
fix: correct image scaling calculation
docs: update installation instructions
```

## 🐛 Issue Reporting

When reporting bugs, please include:
- Browser and version
- Operating system
- FFmpeg version
- Steps to reproduce
- Expected vs actual behavior
- Any error messages
- Sample files (if possible)

## 💡 Feature Requests

For feature requests, please provide:
- Clear description of the feature
- Use case or problem it solves
- Mockups or examples (if applicable)
- Alternative solutions considered

## 🤝 Code of Conduct

- Be respectful and inclusive
- Focus on constructive feedback
- Help newcomers learn and contribute
- Maintain professional communication

## 📞 Getting Help

- Check existing issues and documentation first
- Be specific about your problem
- Include relevant code snippets or error messages
- Share your environment details

## 🎯 Project Goals

- Keep the tool simple and focused
- Maintain cross-platform compatibility
- Ensure generated videos are optimized for size
- Provide clear, helpful user experience

Thank you for contributing to NotebookLM Covers! 🎬
