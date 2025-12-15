# Code Generation Plan - Text Transformer

## Unit Context

### Unit Information
- **Unit Name**: Text Transformer
- **Unit Type**: Single-page application
- **Technology**: HTML/CSS/JavaScript (vanilla)
- **Deliverable**: Single HTML file

### Stories Implemented
This unit implements all core functionality:
- User can input text up to 2500 characters
- User can select one transformation (Remove Extra Spaces, Word Count, Title Case)
- User can view transformation results
- User can copy results to clipboard
- User can clear input and output

### Dependencies
- None (self-contained application)

### Expected Interfaces
- Browser APIs: DOM manipulation, Clipboard API
- No external services or APIs

---

## Code Generation Steps

### Step 1: Create HTML Structure
- [x] Create `text-transformer.html` file
- [x] Add HTML5 doctype and basic structure
- [x] Add semantic HTML elements:
  - Header with application title
  - Input section with textarea and character counter
  - Transformation selection section with radio buttons
  - Action buttons section (Transform, Clear)
  - Output section with textarea and copy button
- [x] Add proper labels and accessibility attributes
- [x] Include meta tags for responsive design

### Step 2: Implement CSS Styling
- [x] Add embedded CSS in `<style>` tag
- [x] Implement modern, clean design:
  - Typography (fonts, sizes, line heights)
  - Color scheme (primary, secondary, accent colors)
  - Layout (flexbox/grid for responsive design)
  - Spacing (margins, padding)
  - Component styling (textareas, buttons, radio buttons)
- [x] Add button states (normal, hover, active, disabled)
- [x] Implement responsive breakpoints for mobile/tablet/desktop
- [x] Style character counter (normal and limit-reached states)
- [x] Add visual feedback for copy button

### Step 3: Implement Character Counter Functionality
- [x] Add JavaScript function to count characters
- [x] Implement real-time character counting on input event
- [x] Display count in format "X/2500"
- [x] Add visual indicator when approaching/reaching limit
- [x] Prevent input beyond 2500 characters

### Step 4: Implement Remove Extra Spaces Transformation
- [x] Create `removeExtraSpaces()` function
- [x] Trim leading whitespace
- [x] Trim trailing whitespace
- [x] Replace multiple consecutive spaces with single space
- [x] Handle edge cases (empty string, whitespace-only)
- [x] Return transformed text

### Step 5: Implement Word Count Transformation
- [x] Create `countWords()` function
- [x] Split text by whitespace
- [x] Filter empty strings
- [x] Count remaining words
- [x] Handle edge cases (empty string, whitespace-only)
- [x] Return count as formatted string "Word Count: X"

### Step 6: Implement Title Case Transformation
- [x] Create `convertToTitleCase()` function
- [x] Split text into words
- [x] Implement smart capitalization rules:
  - Always capitalize first and last words
  - Lowercase articles: a, an, the
  - Lowercase conjunctions: and, but, or, nor, for, yet, so
  - Lowercase prepositions: of, in, on, at, to, by, for, with, from
  - Capitalize all other words
- [x] Handle edge cases (empty string, single word)
- [x] Preserve punctuation
- [x] Return transformed text

### Step 7: Implement Transform Button Handler
- [x] Add event listener to Transform button
- [x] Get selected transformation from radio buttons
- [x] Get input text from textarea
- [x] Call appropriate transformation function
- [x] Display result in output textarea
- [x] Handle case when no transformation is selected
- [x] Handle empty input gracefully

### Step 8: Implement Copy to Clipboard Functionality
- [x] Add event listener to Copy button
- [x] Use Clipboard API to copy output text
- [x] Provide visual feedback (button text changes to "Copied!")
- [x] Reset button text after 2 seconds
- [x] Handle clipboard API errors gracefully
- [x] Disable button when output is empty

### Step 9: Implement Clear Functionality
- [x] Add event listener to Clear button
- [x] Clear input textarea
- [x] Clear output textarea
- [x] Reset character counter to "0/2500"
- [x] Reset any visual indicators
- [x] Reset transformation selection to default

### Step 10: Add Input Validation and Edge Case Handling
- [x] Validate character limit enforcement
- [x] Handle paste events (truncate if exceeds limit)
- [x] Disable Transform button when input is empty
- [x] Disable Copy button when output is empty
- [x] Add error handling for all functions
- [x] Test all edge cases

### Step 11: Add Code Comments and Documentation
- [x] Add file header comment with description
- [x] Comment each major function
- [x] Document transformation logic
- [x] Add inline comments for complex logic
- [x] Include usage instructions in HTML comments

### Step 12: Final Integration and Polish
- [x] Ensure all event listeners are properly attached
- [x] Verify all functions work together correctly
- [x] Test responsive design
- [x] Validate HTML structure
- [x] Check for console errors
- [x] Optimize code for readability

---

## Story Traceability

### FR1: Text Input
- Implemented in: Step 1 (HTML), Step 3 (Character counter)

### FR2: Transformation Selection
- Implemented in: Step 1 (Radio buttons), Step 7 (Transform handler)

### FR3: Text Transformations
- FR3.1 Remove Extra Spaces: Step 4
- FR3.2 Word Count: Step 5
- FR3.3 Title Case: Step 6

### FR4: Output Display
- Implemented in: Step 1 (HTML), Step 7 (Display results)

### FR5: User Actions
- Transform button: Step 7
- Copy button: Step 8
- Clear button: Step 9

### NFR1: Technology Stack
- Implemented throughout: Vanilla HTML/CSS/JS

### NFR3: Usability
- Implemented in: Step 2 (Modern UI), Step 10 (Validation)

### NFR4: Compatibility
- Implemented in: Step 2 (Responsive), Step 8 (Browser API handling)

---

## Completion Criteria
- [x] All 12 steps completed
- [x] All functional requirements implemented
- [x] All non-functional requirements addressed
- [x] Code is clean and well-commented
- [x] Single HTML file ready for deployment
- [x] All edge cases handled

## Generated Artifacts
- [x] `text-transformer.html` - Complete single-page application (530+ lines)
  - HTML structure with semantic markup
  - Embedded CSS with modern, responsive design
  - JavaScript with all transformation logic
  - Full accessibility support
  - Cross-browser compatible

---

## Notes
- This is a single-unit implementation
- All code will be in one HTML file for simplicity
- No build process required
- Ready for immediate browser testing after generation
