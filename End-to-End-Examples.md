## Table of Contents

1. [Front-end](#front-end)  
   - [Basic Setup](#basic-setup)  
   - [Writing a Test](#writing-a-test)  
   - [Running Tests](#running-tests)  
   - [Tips for Writing Tests](#tips-for-writing-tests)  
2. [Back-end](#back-end)  
3. [IA (Artificial Intelligence)](#ia)



## Front-end

### 1. Basic Setup

#### Import Playwright Functions  
Start by importing the necessary functions:  
```javascript
import { test, expect } from '@playwright/test';
```

#### Define the Test Structure  
A basic test structure includes:  
1. **Test Name**: Clearly describe what the test does.  
2. **Page Actions**: Navigate, interact with elements, or check states.  
3. **Assertions**: Verify the expected outcomes.  

Example:  
```javascript
test('test name', async ({ page }) => {
  await page.goto('URL');
  // Interactions and assertions go here
});
```



### 2. Writing a Test

#### Example 1: Check if the Title is Visible  
This test verifies that the "Signify" title appears on the homepage.  
```javascript
test('has title', async ({ page }) => {
  await page.goto('http://localhost:3000/');
  await expect(page.getByText('Signify')).toBeVisible();
});
```

#### Example 2: Verify Button Navigation  
This test checks that clicking the "Learn" button navigates to the correct page.  
```javascript
test('navigate to Learn page', async ({ page }) => {
  await page.goto('http://localhost:3000/');
  await page.getByRole('button', { name: 'Learn' }).click();
  await expect(page).toHaveURL('/learn');
});
```

#### Example 3: Validate Form Behavior  
This test ensures the form displays an error for empty submissions.  
```javascript
test('form validation error', async ({ page }) => {
  await page.goto('http://localhost:3000/signup');
  await page.getByRole('button', { name: 'Sign Up' }).click();
  await expect(page.getByText('All fields are required.')).toBeVisible();
});
```



### 3. Running Tests  

- To run all tests:  
  ```bash
  npx playwright test
  ```

- To run a specific test file:  
  ```bash
  npx playwright test tests/file-name.spec.ts
  ```

- To debug tests with a visible browser:  
  ```bash
  npx playwright test --headed --debug
  ```



### 4. Tips for Writing Tests

- **Use Meaningful Test Names**: Clearly describe what each test checks.  
- **Focus on Accessibility**: Use selectors like `getByRole` or `getByText`.  
- **Keep Tests Short**: Focus each test on one behavior or feature.  
- **Debugging**: Use Playwright's debug tools (`--debug`) to inspect selectors and interactions.  



## Back-end

The back-end of Signify powers the platform's core functionalities, such as data storage, API handling, and user authentication.

### Development Setup

1. **Navigate to the Back-End Folder**:  
   ```bash
   cd trio-signo-back
   ```

2. **Install Dependencies**:  
   ```bash
   npm install
   ```

3. **Database Configuration**:  
   Create a `.env` file with the following content to configure your PostgreSQL database:  
   ```env
   DATABASE_URL=postgresql://user:password@localhost:5432/signify
   ```

4. **Run Tests**:  
   Execute tests to verify the functionality:  
   ```bash
   npm test
   ```



## IA (Artificial Intelligence)

Signify leverages artificial intelligence to enhance the learning experience by providing real-time sign language recognition and personalized feedback.

### AI Features

1. **Sign Recognition**:  
   The AI model, built using PyTorch, can recognize and analyze signs made by users in real-time.  

2. **Gamified Feedback**:  
   The AI assesses user performance and provides immediate feedback, encouraging engagement.

3. **Adaptive Learning**:  
   The system tracks user progress and adapts the difficulty level accordingly.  

---

### Development Setup for AI

1. **Install AI Dependencies**:  
   Ensure you have Python installed along with required libraries:  
   ```bash
   pip install torch torchvision
   ```

2. **Load Pre-trained Models**:  
   Download or train a model for sign language recognition. Example script to load a model:  
   ```python
   import torch
   model = torch.load('model/signify_model.pt')
   model.eval()
   ```

3. **Testing the AI System**:  
   Run the test