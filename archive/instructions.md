Project Context: Dimeshift Test Conversion

  Objective:
  The overarching goal is to systematically translate all Java-based End-to-End (E2E) test cases found within the
  po-test/ClassUnderTestApogen_ESTest.java file into a single, consolidated JavaScript test file located at
  dimeshift/includes/test/e2e-wallet-actions.test.js. This translation must strictly adhere to the existing Selenium WebDriver setup and
  conventions already established in dimeshift/includes/test/e2e-wallet-actions.test.js, ensuring the newly translated tests are fully
  runnable via npm test.

  A critical constraint for this task is that the translation process must not involve the creation of a new JavaScript Page Object (PO) 
  model or any other separate test framework structures or files. Instead, the focus is solely on replicating the behavioral logic of each
  Java test case directly into the e2e-wallet-actions.test.js file, leveraging the existing Selenium WebDriver API calls and the
  established test structure (e.g., describe, it, before, after, beforeEach blocks). The output of this process will be the updated content
   of dimeshift/includes/test/e2e-wallet-actions.test.js, which will be provided to the user for manual integration into their actual
  project directory.