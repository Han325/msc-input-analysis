### **Instructions for Gemini CLI: E2E Test Translation**

**Objective:** Translate Java-based Selenium E2E tests (e.g., from `ClassUnderTestApogen_ESTest.java` and similar files) into JavaScript Selenium WebDriver tests.

**Output Target:** All translated test cases and associated code must be written into the specified target file (e.g., `dimeshift/includes/test/e2e-wallet-actions.test.js`). Do not output code directly to the console unless explicitly requested for debugging.

**Core Principle: Strict Behavioral Fidelity:**
*   **Replicate Exact UI Flow:** The translation must strictly replicate the precise sequence of UI interactions (clicks, text inputs, navigations, waits for elements) as observed in the Java test methods.
*   **No Unrequested Additions:** DO NOT introduce any new steps, actions, or UI interactions (e.g., additional registration steps, login sequences, extra clicks, or navigations) that are not explicitly present in the Java source code being translated.
*   **Direct Equivalents:** Map Java Page Object methods (e.g., `page.clickOn(locator)`, `page.typeJS(locator, text)`, `page.register(...)`) to their direct, robust Selenium WebDriver JavaScript equivalents.
    *   Prioritize robust Selenium waits (e.g., `driver.wait(until.elementIsVisible(driver.findElement(locator)), timeout)`) before interacting with elements.
    *   Use `driver.executeScript("arguments[0].click();", element)` for clicks where flakiness is observed, as it often bypasses `StaleElementReferenceError`.
    *   Re-locate elements after waits if the DOM is expected to change.
*   **State Management:** Assume the application's state (e.g., logged-in status, page context) is managed by the application's natural flow or by explicit actions within the Java test. Do not add implicit state management unless directly translated from the Java source.

**Database Reset:**
*   Assume the database reset is handled externally (e.g., via a pre-test shell script in `package.json` or manual execution). Do NOT implement database reset logic within the JavaScript test file itself unless explicitly instructed to do so.

**Debugging Protocol (if errors occur):**
*   If a test fails, provide the exact error message and stack trace.
*   If requested, output the current page URL and the full HTML source of the page at the point of failure to the console (`process.stdout.write`) for immediate diagnosis.

**Clarification:** If any instruction is unclear, or if a direct translation seems problematic, you MUST ask for clarification before proceeding.
