### Writing E2E Tests with Playwright  

This guide explains how to write and run an end-to-end (E2E) test for the Signify front-end using **Playwright**.

---

### 1. **Basic Setup**  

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

---

### 2. **Writing a Test**  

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

---

### 3. **Running Tests**  

To run all tests:  
```bash
npx playwright test
```

To run a specific test file:  
```bash
npx playwright test tests/file-name.spec.ts
```

To debug tests with a visible browser:  
```bash
npx playwright test --headed --debug
```

---

### 4. **Tips for Writing Tests**  

- **Use Meaningful Test Names**: Clearly describe what each test checks.  
- **Focus on Accessibility**: Use selectors like `getByRole` or `getByText`.  
- **Keep Tests Short**: Focus each test on one behavior or feature.  
- **Debugging**: Use Playwright's debug tools (`--debug`) to inspect selectors and interactions.  

By following this guide, you can write reliable tests to ensure the Signify front-end performs as expected.

## 🧪 Running Tests

#### Front-End

```bash
cd trio-signo-front
npm test
```

#### Back-End

```bash
cd trio-signo-back
npm test
```